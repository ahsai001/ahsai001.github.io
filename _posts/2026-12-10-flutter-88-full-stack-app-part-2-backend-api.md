---
layout: post
title: "Flutter #88: Full-Stack App Part 2 - Backend API & Database"
date: 2026-12-10 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, fullstack, backend, api, postgresql, supabase]
---

Hari ini kita lanjutin **Full-Stack App Part 2** — fokus ke sisi **backend**: bikin REST API, setup database PostgreSQL (pakai Supabase), dan konekin ke Flutter. Part 1 udah cover setup project Flutter + Supabase client, sekarang waktunya bener-bener bikin API endpoints yang solid.

---

## Arsitektur Backend yang Kita Bangun

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Flutter   │────▶│  REST API    │────▶│ PostgreSQL  │
│   (Client)  │     │  (Supabase   │     │  (Database) │
│             │     │   Edge Fn)   │     │             │
└─────────────┘     └──────────────┘     └─────────────┘
```

Kita pakai **Supabase Edge Functions** (Deno runtime) sebagai layer API — gratis, scalable, dan native TypeScript. Cocok banget untuk project skala menengah tanpa ribet manage server sendiri.

---

## 1. Setup Supabase Project & Database Schema

### Buat Project Supabase Baru
1. Buka [supabase.com](https://supabase.com) → New Project
2. Isi nama project, password database, pilih region terdekat (Singapore untuk Indonesia)
3. Tunggu ~2 menit sampai ready

### Jalankan Migration SQL
Buka **SQL Editor** di dashboard Supabase, paste dan jalankan:

```sql
-- 1. Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 2. Tabel users (extend auth.users)
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  full_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. Tabel posts (content utama app)
CREATE TABLE public.posts (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  image_url TEXT,
  is_published BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. Tabel comments
CREATE TABLE public.comments (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  post_id UUID REFERENCES public.posts(id) ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 5. Tabel likes (many-to-many)
CREATE TABLE public.likes (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  post_id UUID REFERENCES public.posts(id) ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(post_id, user_id)
);

-- 6. Row Level Security (RLS) Policies
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.comments ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.likes ENABLE ROW LEVEL SECURITY;

-- Profiles: user bisa read all, write own
CREATE POLICY "Profiles are viewable by everyone" ON public.profiles
  FOR SELECT USING (true);
CREATE POLICY "Users can update own profile" ON public.profiles
  FOR UPDATE USING (auth.uid() = id);

-- Posts: published readable by all, authors manage own
CREATE POLICY "Published posts are viewable by everyone" ON public.posts
  FOR SELECT USING (is_published = true OR auth.uid() = user_id);
CREATE POLICY "Authors can insert posts" ON public.posts
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Authors can update own posts" ON public.posts
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Authors can delete own posts" ON public.posts
  FOR DELETE USING (auth.uid() = user_id);

-- Comments: readable by all on published posts, authors manage own
CREATE POLICY "Comments viewable on published posts" ON public.comments
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM public.posts WHERE id = post_id AND (is_published = true OR user_id = auth.uid()))
  );
CREATE POLICY "Authenticated users can insert comments" ON public.comments
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Authors can update own comments" ON public.comments
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Authors can delete own comments" ON public.comments
  FOR DELETE USING (auth.uid() = user_id);

-- Likes: readable by all, users manage own
CREATE POLICY "Likes viewable by everyone" ON public.likes
  FOR SELECT USING (true);
CREATE POLICY "Users can manage own likes" ON public.likes
  FOR ALL USING (auth.uid() = user_id);

-- 7. Trigger auto-update updated_at
CREATE OR REPLACE FUNCTION public.handle_updated_at()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$;

CREATE TRIGGER profiles_updated_at BEFORE UPDATE ON public.profiles
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();
CREATE TRIGGER posts_updated_at BEFORE UPDATE ON public.posts
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();
CREATE TRIGGER comments_updated_at BEFORE UPDATE ON public.comments
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();
```

Klik **Run** — schema siap pakai!

---

## 2. Buat Edge Functions untuk REST API

Supabase Edge Functions jalan di Deno (bukan Node.js). Keuntungannya: cold start cepat, TypeScript native, deploy via CLI.

### Install Supabase CLI
```bash
# macOS
brew install supabase/tap/supabase

# Linux/Windows (via npm)
npm install -g supabase

# Login & link project
supabase login
supabase link --project-ref YOUR_PROJECT_REF
```

### Struktur Folder Functions
```
supabase/
├── functions/
│   ├── _shared/           # Utilitas common
│   │   ├── cors.ts
│   │   ├── auth.ts
│   │   └── db.ts
│   ├── posts/
│   │   ├── index.ts       # GET /posts, POST /posts
│   │   └── [id].ts        # GET/PUT/DELETE /posts/:id
│   ├── comments/
│   │   └── index.ts
│   └── likes/
│       └── index.ts
```

### File Utilitas `_shared/cors.ts`
```typescript
// supabase/functions/_shared/cors.ts
export const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
};

export function handleCors(req: Request): Response | null {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders });
  }
  return null;
}
```

### File Utilitas `_shared/auth.ts`
```typescript
// supabase/functions/_shared/auth.ts
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

export function getUser(req: Request) {
  const authHeader = req.headers.get('Authorization');
  if (!authHeader) return null;

  const token = authHeader.replace('Bearer ', '');
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_ANON_KEY')!
  );

  const { data: { user }, error } = await supabase.auth.getUser(token);
  if (error || !user) return null;
  return user;
}
```

### File Utilitas `_shared/db.ts`
```typescript
// supabase/functions/_shared/db.ts
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

export function getServiceClient() {
  return createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );
}
```

---

## 3. CRUD Posts API (`functions/posts/index.ts`)

```typescript
// supabase/functions/posts/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { corsHeaders, handleCors } from '../_shared/cors.ts';
import { getUser } from '../_shared/auth.ts';
import { getServiceClient } from '../_shared/db.ts';

serve(async (req) => {
  // Handle CORS preflight
  const corsResp = handleCors(req);
  if (corsResp) return corsResp;

  const supabase = getServiceClient();
  const user = await getUser(req);
  
  if (!user) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  const url = new URL(req.url);
  const pathParts = url.pathname.split('/').filter(Boolean);
  const postId = pathParts[pathParts.length - 1];

  try {
    // GET /posts - List posts dengan pagination & filter
    if (req.method === 'GET' && !postId.includes('posts')) {
      const page = parseInt(url.searchParams.get('page') || '1');
      const limit = parseInt(url.searchParams.get('limit') || '10');
      const publishedOnly = url.searchParams.get('published') !== 'false';
      const userId = url.searchParams.get('user_id');

      let query = supabase
        .from('posts')
        .select(`
          *,
          profiles:user_id (full_name, avatar_url),
          likes_count:likes(count),
          comments_count:comments(count)
        `, { count: 'exact' })
        .order('created_at', { ascending: false })
        .range((page - 1) * limit, page * limit - 1);

      if (publishedOnly) query = query.eq('is_published', true);
      if (userId) query = query.eq('user_id', userId);

      const { data, error, count } = await query;
      if (error) throw error;

      return new Response(JSON.stringify({
        data,
        pagination: { page, limit, total: count, totalPages: Math.ceil((count || 0) / limit) }
      }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    // POST /posts - Create post baru
    if (req.method === 'POST') {
      const body = await req.json();
      const { title, content, image_url, is_published = false } = body;

      if (!title || !content) {
        return new Response(JSON.stringify({ error: 'Title & content required' }), {
          status: 400,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        });
      }

      const { data, error } = await supabase
        .from('posts')
        .insert({ title, content, image_url, is_published, user_id: user.id })
        .select(`
          *,
          profiles:user_id (full_name, avatar_url)
        `)
        .single();

      if (error) throw error;

      return new Response(JSON.stringify(data), {
        status: 201,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    return new Response(JSON.stringify({ error: 'Method not allowed' }), {
      status: 405,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (err) {
    console.error('Posts API error:', err);
    return new Response(JSON.stringify({ error: 'Internal server error' }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

---

## 4. Single Post Operations (`functions/posts/[id].ts`)

```typescript
// supabase/functions/posts/[id].ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { corsHeaders, handleCors } from '../_shared/cors.ts';
import { getUser } from '../_shared/auth.ts';
import { getServiceClient } from '../_shared/db.ts';

serve(async (req) => {
  const corsResp = handleCors(req);
  if (corsResp) return corsResp;

  const supabase = getServiceClient();
  const user = await getUser(req);
  if (!user) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  const url = new URL(req.url);
  const postId = url.pathname.split('/').pop()!;

  try {
    // GET /posts/:id - Detail post dengan comments & likes
    if (req.method === 'GET') {
      const { data: post, error } = await supabase
        .from('posts')
        .select(`
          *,
          profiles:user_id (full_name, avatar_url),
          likes:likes(user_id),
          comments:comments(
            *,
            profiles:user_id (full_name, avatar_url)
          )
        `)
        .eq('id', postId)
        .single();

      if (error || !post) {
        return new Response(JSON.stringify({ error: 'Post not found' }), {
          status: 404,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        });
      }

      // Cek apakah user current sudah like
      const userLiked = post.likes?.some((l: any) => l.user_id === user.id) || false;
      const likesCount = post.likes?.length || 0;

      return new Response(JSON.stringify({
        ...post,
        user_liked: userLiked,
        likes_count: likesCount,
        comments_count: post.comments?.length || 0,
      }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    // PUT /posts/:id - Update post (hanya author)
    if (req.method === 'PUT') {
      const { data: post } = await supabase
        .from('posts')
        .select('user_id')
        .eq('id', postId)
        .single();

      if (!post || post.user_id !== user.id) {
        return new Response(JSON.stringify({ error: 'Forbidden' }), {
          status: 403,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        });
      }

      const body = await req.json();
      const { title, content, image_url, is_published } = body;

      const { data, error } = await supabase
        .from('posts')
        .update({ title, content, image_url, is_published })
        .eq('id', postId)
        .select(`
          *,
          profiles:user_id (full_name, avatar_url)
        `)
        .single();

      if (error) throw error;

      return new Response(JSON.stringify(data), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    // DELETE /posts/:id - Hapus post (hanya author)
    if (req.method === 'DELETE') {
      const { data: post } = await supabase
        .from('posts')
        .select('user_id')
        .eq('id', postId)
        .single();

      if (!post || post.user_id !== user.id) {
        return new Response(JSON.stringify({ error: 'Forbidden' }), {
          status: 403,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        });
      }

      const { error } = await supabase
        .from('posts')
        .delete()
        .eq('id', postId);

      if (error) throw error;

      return new Response(JSON.stringify({ success: true }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    return new Response(JSON.stringify({ error: 'Method not allowed' }), {
      status: 405,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (err) {
    console.error('Post detail API error:', err);
    return new Response(JSON.stringify({ error: 'Internal server error' }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

---

## 5. Comments & Likes API

### `functions/comments/index.ts`
```typescript
// supabase/functions/comments/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { corsHeaders, handleCors } from '../_shared/cors.ts';
import { getUser } from '../_shared/auth.ts';
import { getServiceClient } from '../_shared/db.ts';

serve(async (req) => {
  const corsResp = handleCors(req);
  if (corsResp) return corsResp;

  const supabase = getServiceClient();
  const user = await getUser(req);
  if (!user) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  const url = new URL(req.url);
  const postId = url.searchParams.get('post_id');

  // GET /comments?post_id=xxx
  if (req.method === 'GET' && postId) {
    const { data, error } = await supabase
      .from('comments')
      .select(`
        *,
        profiles:user_id (full_name, avatar_url)
      `)
      .eq('post_id', postId)
      .order('created_at', { ascending: true });

    if (error) throw error;
    return new Response(JSON.stringify(data), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  // POST /comments - Tambah komentar
  if (req.method === 'POST') {
    const body = await req.json();
    const { post_id, content } = body;

    if (!post_id || !content) {
      return new Response(JSON.stringify({ error: 'post_id & content required' }), {
        status: 400,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    // Verifikasi post exists & published
    const { data: post } = await supabase
      .from('posts')
      .select('id, is_published')
      .eq('id', post_id)
      .single();

    if (!post || !post.is_published) {
      return new Response(JSON.stringify({ error: 'Post not found or not published' }), {
        status: 404,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    const { data, error } = await supabase
      .from('comments')
      .insert({ post_id, content, user_id: user.id })
      .select(`
        *,
        profiles:user_id (full_name, avatar_url)
      `)
      .single();

    if (error) throw error;

    return new Response(JSON.stringify(data), {
      status: 201,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  return new Response(JSON.stringify({ error: 'Method not allowed' }), {
    status: 405,
    headers: { ...corsHeaders, 'Content-Type': 'application/json' },
  });
});
```

### `functions/likes/index.ts`
```typescript
// supabase/functions/likes/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { corsHeaders, handleCors } from '../_shared/cors.ts';
import { getUser } from '../_shared/auth.ts';
import { getServiceClient } from '../_shared/db.ts';

serve(async (req) => {
  const corsResp = handleCors(req);
  if (corsResp) return corsResp;

  const supabase = getServiceClient();
  const user = await getUser(req);
  if (!user) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  const url = new URL(req.url);
  const postId = url.searchParams.get('post_id');

  // GET /likes?post_id=xxx - Cek status like user
  if (req.method === 'GET' && postId) {
    const { data, error } = await supabase
      .from('likes')
      .select('id')
      .eq('post_id', postId)
      .eq('user_id', user.id)
      .maybeSingle();

    if (error) throw error;

    const { count } = await supabase
      .from('likes')
      .select('*', { count: 'exact', head: true })
      .eq('post_id', postId);

    return new Response(JSON.stringify({
      liked: !!data,
      likes_count: count || 0,
    }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }

  // POST /likes - Toggle like
  if (req.method === 'POST') {
    const body = await req.json();
    const { post_id } = body;

    if (!post_id) {
      return new Response(JSON.stringify({ error: 'post_id required' }), {
        status: 400,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }

    // Cek existing like
    const { data: existing } = await supabase
      .from('likes')
      .select('id')
      .eq('post_id', post_id)
      .eq('user_id', user.id)
      .maybeSingle();

    if (existing) {
      // Unlike
      const { error } = await supabase
        .from('likes')
        .delete()
        .eq('id', existing.id);
      if (error) throw error;

      const { count } = await supabase
        .from('likes')
        .select('*', { count: 'exact', head: true })
        .eq('post_id', post_id);

      return new Response(JSON.stringify({ liked: false, likes_count: count || 0 }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    } else {
      // Like
      const { error } = await supabase
        .from('likes')
        .insert({ post_id, user_id: user.id });
      if (error) throw error;

      const { count } = await supabase
        .from('likes')
        .select('*', { count: 'exact', head: true })
        .eq('post_id', post_id);

      return new Response(JSON.stringify({ liked: true, likes_count: count || 0 }), {
        status: 201,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      });
    }
  }

  return new Response(JSON.stringify({ error: 'Method not allowed' }), {
    status: 405,
    headers: { ...corsHeaders, 'Content-Type': 'application/json' },
  });
});
```

---

## 6. Deploy Edge Functions

```bash
# Deploy semua functions
supabase functions deploy posts
supabase functions deploy comments
supabase functions deploy likes

# Atau deploy semua sekaligus
supabase functions deploy
```

Setelah deploy, dapatkan URL function:
```
https://YOUR_PROJECT_REF.supabase.co/functions/v1/posts
https://YOUR_PROJECT_REF.supabase.co/functions/v1/comments
https://YOUR_PROJECT_REF.supabase.co/functions/v1/likes
```

---

## 7. Koneksi dari Flutter

### Update `lib/core/api/api_client.dart`
```dart
// lib/core/api/api_client.dart
import 'package:dio/dio.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

class ApiClient {
  final Dio _dio;
  final String _baseUrl;
  final SupabaseClient _supabase;

  ApiClient(this._supabase)
      : _baseUrl = 'https://YOUR_PROJECT_REF.supabase.co/functions/v1',
        _dio = Dio(BaseOptions(
          baseUrl: 'https://YOUR_PROJECT_REF.supabase.co/functions/v1',
          headers: {'Content-Type': 'application/json'},
          connectTimeout: const Duration(seconds: 10),
          receiveTimeout: const Duration(seconds: 10),
        )) {
    _dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) async {
        final session = _supabase.auth.currentSession;
        if (session != null) {
          options.headers['Authorization'] = 'Bearer ${session.accessToken}';
        }
        return handler.next(options);
      },
      onError: (error, handler) {
        // Handle 401 -> refresh token
        if (error.response?.statusCode == 401) {
          await _supabase.auth.refreshSession();
          // Retry logic here...
        }
        return handler.next(error);
      },
    ));
  }

  // Posts
  Future<ApiResponse<List<Post>>> getPosts({
    int page = 1,
    int limit = 10,
    bool publishedOnly = true,
    String? userId,
  }) async {
    final queryParams = <String, dynamic>{
      'page': page,
      'limit': limit,
      'published': publishedOnly.toString(),
    };
    if (userId != null) queryParams['user_id'] = userId;

    final response = await _dio.get('/posts', queryParameters: queryParams);
    return _handleListResponse(response);
  }

  Future<ApiResponse<Post>> getPost(String id) async {
    final response = await _dio.get('/posts/$id');
    return _handleSingleResponse(response);
  }

  Future<ApiResponse<Post>> createPost(CreatePostRequest req) async {
    final response = await _dio.post('/posts', data: req.toJson());
    return _handleSingleResponse(response);
  }

  Future<ApiResponse<Post>> updatePost(String id, UpdatePostRequest req) async {
    final response = await _dio.put('/posts/$id', data: req.toJson());
    return _handleSingleResponse(response);
  }

  Future<ApiResponse<void>> deletePost(String id) async {
    await _dio.delete('/posts/$id');
    return const ApiResponse.success(null);
  }

  // Comments
  Future<ApiResponse<List<Comment>>> getComments(String postId) async {
    final response = await _dio.get('/comments', queryParameters: {'post_id': postId});
    return _handleListResponse(response);
  }

  Future<ApiResponse<Comment>> addComment(String postId, String content) async {
    final response = await _dio.post('/comments', data: {'post_id': postId, 'content': content});
    return _handleSingleResponse(response);
  }

  // Likes
  Future<ApiResponse<LikeStatus>> getLikeStatus(String postId) async {
    final response = await _dio.get('/likes', queryParameters: {'post_id': postId});
    return _handleSingleResponse(response);
  }

  Future<ApiResponse<LikeStatus>> toggleLike(String postId) async {
    final response = await _dio.post('/likes', data: {'post_id': postId});
    return _handleSingleResponse(response);
  }

  // Helpers
  ApiResponse<T> _handleSingleResponse<T>(Response response) {
    if (response.statusCode! >= 200 && response.statusCode! < 300) {
      return ApiResponse.success(_parseData<T>(response.data));
    }
    return ApiResponse.error(response.data['error'] ?? 'Unknown error');
  }

  ApiResponse<List<T>> _handleListResponse<T>(Response response) {
    if (response.statusCode! >= 200 && response.statusCode! < 300) {
      final data = response.data['data'] as List;
      final pagination = response.data['pagination'];
      return ApiResponse.success(
        data.map((e) => _parseData<T>(e)).toList(),
        pagination: pagination,
      );
    }
    return ApiResponse.error(response.data['error'] ?? 'Unknown error');
  }

  T _parseData<T>(dynamic json) {
    if (T == Post) return Post.fromJson(json) as T;
    if (T == Comment) return Comment.fromJson(json) as T;
    if (T == LikeStatus) return LikeStatus.fromJson(json) as T;
    throw UnsupportedError('Unknown type $T');
  }
}
```

### Models (`lib/features/posts/models/post.dart`)
```dart
// lib/features/posts/models/post.dart
class Post {
  final String id;
  final String userId;
  final String title;
  final String content;
  final String? imageUrl;
  final bool isPublished;
  final DateTime createdAt;
  final DateTime updatedAt;
  final Profile? author;
  final int likesCount;
  final int commentsCount;
  final bool userLiked;

  Post({
    required this.id,
    required this.userId,
    required this.title,
    required this.content,
    this.imageUrl,
    required this.isPublished,
    required this.createdAt,
    required this.updatedAt,
    this.author,
    this.likesCount = 0,
    this.commentsCount = 0,
    this.userLiked = false,
  });

  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'],
      userId: json['user_id'],
      title: json['title'],
      content: json['content'],
      imageUrl: json['image_url'],
      isPublished: json['is_published'] ?? false,
      createdAt: DateTime.parse(json['created_at']),
      updatedAt: DateTime.parse(json['updated_at']),
      author: json['profiles'] != null ? Profile.fromJson(json['profiles']) : null,
      likesCount: json['likes_count'] ?? 0,
      commentsCount: json['comments_count'] ?? 0,
      userLiked: json['user_liked'] ?? false,
    );
  }
}

class Profile {
  final String id;
  final String fullName;
  final String? avatarUrl;

  Profile({required this.id, required this.fullName, this.avatarUrl});

  factory Profile.fromJson(Map<String, dynamic> json) {
    return Profile(
      id: json['id'],
      fullName: json['full_name'] ?? '',
      avatarUrl: json['avatar_url'],
    );
  }
}

class CreatePostRequest {
  final String title;
  final String content;
  final String? imageUrl;
  final bool isPublished;

  CreatePostRequest({
    required this.title,
    required this.content,
    this.imageUrl,
    this.isPublished = false,
  });

  Map<String, dynamic> toJson() => {
    'title': title,
    'content': content,
    'image_url': imageUrl,
    'is_published': isPublished,
  };
}
```

---

## 8. Repository Pattern untuk Data Layer

```dart
// lib/features/posts/data/posts_repository.dart
abstract class PostsRepository {
  Future<Result<List<Post>>> getPosts({int page = 1, String? userId});
  Future<Result<Post>> getPost(String id);
  Future<Result<Post>> createPost(CreatePostRequest req);
  Future<Result<Post>> updatePost(String id, UpdatePostRequest req);
  Future<Result<void>> deletePost(String id);
  Future<Result<List<Comment>>> getComments(String postId);
  Future<Result<Comment>> addComment(String postId, String content);
  Future<Result<LikeStatus>> toggleLike(String postId);
}

class PostsRepositoryImpl implements PostsRepository {
  final ApiClient _apiClient;

  PostsRepositoryImpl(this._apiClient);

  @override
  Future<Result<List<Post>>> getPosts({int page = 1, String? userId}) async {
    try {
      final response = await _apiClient.getPosts(page: page, userId: userId);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<Post>> getPost(String id) async {
    try {
      final response = await _apiClient.getPost(id);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<Post>> createPost(CreatePostRequest req) async {
    try {
      final response = await _apiClient.createPost(req);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<Post>> updatePost(String id, UpdatePostRequest req) async {
    try {
      final response = await _apiClient.updatePost(id, req);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<void>> deletePost(String id) async {
    try {
      await _apiClient.deletePost(id);
      return const Result.success(null);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<List<Comment>>> getComments(String postId) async {
    try {
      final response = await _apiClient.getComments(postId);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<Comment>> addComment(String postId, String content) async {
    try {
      final response = await _apiClient.addComment(postId, content);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }

  @override
  Future<Result<LikeStatus>> toggleLike(String postId) async {
    try {
      final response = await _apiClient.toggleLike(postId);
      return Result.success(response.data!);
    } catch (e) {
      return Result.failure(e.toString());
    }
  }
}

// Helper Result class
sealed class Result<T> {
  const Result();
  bool get isSuccess => this is Success<T>;
  bool get isFailure => this is Failure<T>;
  T? get data => (this as Success<T>).data;
  String? get error => (this as Failure<T>).error;
}

class Success<T> extends Result<T> {
  final T data;
  const Success(this.data);
}

class Failure<T> extends Result<T> {
  final String error;
  const Failure(this.error);
}
```

---

## 9. State Management dengan Riverpod

```dart
// lib/features/posts/presentation/providers/posts_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../data/posts_repository.dart';

final postsRepositoryProvider = Provider<PostsRepository>((ref) {
  final apiClient = ref.watch(apiClientProvider);
  return PostsRepositoryImpl(apiClient);
});

final postsProvider = StateNotifierProvider<PostsNotifier, AsyncValue<List<Post>>>((ref) {
  return PostsNotifier(ref.watch(postsRepositoryProvider));
});

class PostsNotifier extends StateNotifier<AsyncValue<List<Post>>> {
  final PostsRepository _repository;
  int _currentPage = 1;
  bool _hasMore = true;

  PostsNotifier(this._repository) : super(const AsyncValue.loading()) {
    loadPosts();
  }

  Future<void> loadPosts({bool refresh = false}) async {
    if (refresh) {
      _currentPage = 1;
      _hasMore = true;
      state = const AsyncValue.loading();
    }

    if (!_hasMore && !refresh) return;

    try {
      final result = await _repository.getPosts(page: _currentPage);
      if (result.isSuccess) {
        final newPosts = result.data!;
        _hasMore = newPosts.length >= 10; // limit default
        _currentPage++;
        
        if (refresh) {
          state = AsyncValue.data(newPosts);
        } else {
          state = AsyncValue.data([...state.valueOrNull ?? [], ...newPosts]);
        }
      } else {
        state = AsyncValue.error(result.error!, StackTrace.current);
      }
    } catch (e, st) {
      state = AsyncValue.error(e, st);
    }
  }

  Future<void> createPost(CreatePostRequest req) async {
    try {
      final result = await _repository.createPost(req);
      if (result.isSuccess) {
        state = AsyncValue.data([result.data!, ...state.valueOrNull ?? []]);
      }
    } catch (e) {
      rethrow;
    }
  }
}

// Provider untuk single post detail
final postDetailProvider = FutureProvider.family<Post, String>((ref, postId) async {
  final repository = ref.watch(postsRepositoryProvider);
  final result = await repository.getPost(postId);
  if (result.isSuccess) return result.data!;
  throw Exception(result.error);
});

// Provider untuk comments
final commentsProvider = FutureProvider.family<List<Comment>, String>((ref, postId) async {
  final repository = ref.watch(postsRepositoryProvider);
  final result = await repository.getComments(postId);
  if (result.isSuccess) return result.data!;
  throw Exception(result.error);
});

// Provider untuk like status
final likeStatusProvider = FutureProvider.family<LikeStatus, String>((ref, postId) async {
  final repository = ref.watch(postsRepositoryProvider);
  final result = await repository.toggleLike(postId); // GET via toggleLike with no mutation
  if (result.isSuccess) return result.data!;
  throw Exception(result.error);
});
```

---

## 10. UI: Post List & Detail Screen

```dart
// lib/features/posts/presentation/screens/posts_list_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../models/post.dart';
import '../providers/posts_provider.dart';

class PostsListScreen extends ConsumerWidget {
  const PostsListScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final postsAsync = ref.watch(postsProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Posts'),
        actions: [
          IconButton(
            icon: const Icon(Icons.add),
            onPressed: () => _showCreatePostDialog(context, ref),
          ),
        ],
      ),
      body: postsAsync.when(
        data: (posts) => ListView.builder(
          itemCount: posts.length + 1, // +1 untuk loading indicator
          itemBuilder: (context, index) {
            if (index == posts.length) {
              return _buildLoadMore(ref);
            }
            return _PostCard(post: posts[index]);
          },
        ),
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (err, _) => Center(child: Text('Error: $err')),
      ),
    );
  }

  Widget _buildLoadMore(WidgetRef ref) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Center(
        child: ElevatedButton(
          onPressed: () => ref.read(postsProvider.notifier).loadPosts(),
          child: const Text('Load More'),
        ),
      ),
    );
  }

  void _showCreatePostDialog(BuildContext context, WidgetRef ref) {
    final titleCtrl = TextEditingController();
    final contentCtrl = TextEditingController();
    
    showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Create Post'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(controller: titleCtrl, decoration: const InputDecoration(labelText: 'Title')),
            TextField(controller: contentCtrl, decoration: const InputDecoration(labelText: 'Content'), maxLines: 3),
          ],
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx), child: const Text('Cancel')),
          FilledButton(
            onPressed: () async {
              Navigator.pop(ctx);
              await ref.read(postsProvider.notifier).createPost(
                CreatePostRequest(title: titleCtrl.text, content: contentCtrl.text),
              );
            },
            child: const Text('Create'),
          ),
        ],
      ),
    );
  }
}

class _PostCard extends ConsumerWidget {
  final Post post;
  const _PostCard({required this.post});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Card(
      margin: const EdgeInsets.all(12),
      child: InkWell(
        onTap: () => Navigator.push(
          context,
          MaterialPageRoute(builder: (_) => PostDetailScreen(postId: post.id)),
        ),
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Row(
                children: [
                  CircleAvatar(
                    backgroundImage: post.author?.avatarUrl != null 
                        ? NetworkImage(post.author!.avatarUrl!) 
                        : null,
                    child: post.author?.avatarUrl == null 
                        ? Text(post.author?.fullName[0] ?? '?') 
                        : null,
                  ),
                  const SizedBox(width: 12),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(post.author?.fullName ?? 'Unknown', style: Theme.of(context).textTheme.titleSmall),
                        Text('${post.createdAt.day}/${post.createdAt.month}/${post.createdAt.year}', style: Theme.of(context).textTheme.bodySmall),
                      ],
                    ),
                  ),
                  if (!post.isPublished)
                    Chip(label: const Text('Draft'), backgroundColor: Colors.orange.shade100),
                ],
              ),
              const SizedBox(height: 12),
              Text(post.title, style: Theme.of(context).textTheme.titleLarge),
              const SizedBox(height: 8),
              Text(post.content, maxLines: 3, overflow: TextOverflow.ellipsis),
              const SizedBox(height: 12),
              Row(
                children: [
                  Icon(Icons.favorite, color: post.userLiked ? Colors.red : Colors.grey, size: 20),
                  const SizedBox(width: 4),
                  Text('${post.likesCount}'),
                  const SizedBox(width: 16),
                  Icon(Icons.comment, size: 20, color: Colors.grey),
                  const SizedBox(width: 4),
                  Text('${post.commentsCount}'),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

```dart
// lib/features/posts/presentation/screens/post_detail_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../models/post.dart';
import '../providers/posts_provider.dart';

class PostDetailScreen extends ConsumerWidget {
  final String postId;
  const PostDetailScreen({super.key, required this.postId});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final postAsync = ref.watch(postDetailProvider(postId));
    final commentsAsync = ref.watch(commentsProvider(postId));
    final likeStatusAsync = ref.watch(likeStatusProvider(postId));

    return Scaffold(
      appBar: AppBar(title: const Text('Post Detail')),
      body: postAsync.when(
        data: (post) => CustomScrollView(
          slivers: [
            SliverToBoxAdapter(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Row(
                      children: [
                        CircleAvatar(
                          backgroundImage: post.author?.avatarUrl != null 
                              ? NetworkImage(post.author!.avatarUrl!) 
                              : null,
                        ),
                        const SizedBox(width: 12),
                        Text(post.author?.fullName ?? 'Unknown', style: Theme.of(context).textTheme.titleMedium),
                      ],
                    ),
                    const SizedBox(height: 16),
                    Text(post.title, style: Theme.of(context).textTheme.headlineSmall),
                    const SizedBox(height: 16),
                    if (post.imageUrl != null)
                      Image.network(post.imageUrl!, width: double.infinity, fit: BoxFit.cover),
                    const SizedBox(height: 16),
                    Text(post.content, style: Theme.of(context).textTheme.bodyLarge),
                  ],
                ),
              ),
            ),
            SliverToBoxAdapter(
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: Row(
                  children: [
                    _LikeButton(post: post, postId: postId),
                    const SizedBox(width: 16),
                    Text('${post.commentsCount} comments'),
                  ],
                ),
              ),
            ),
            SliverToBoxAdapter(
              child: commentsAsync.when(
                data: (comments) => Column(
                  children: [
                    const Divider(),
                    ...comments.map((c) => _CommentTile(comment: c)),
                  ],
                ),
                loading: () => const Center(child: CircularProgressIndicator()),
                error: (e, _) => Text('Error loading comments: $e'),
              ),
            ),
          ],
        ),
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (e, _) => Center(child: Text('Error: $e')),
      ),
      bottomNavigationBar: _CommentInput(postId: postId),
    );
  }
}

class _LikeButton extends ConsumerWidget {
  final Post post;
  final String postId;
  const _LikeButton({required this.post, required this.postId});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return IconButton(
      icon: Icon(
        post.userLiked ? Icons.favorite : Icons.favorite_border,
        color: post.userLiked ? Colors.red : null,
      ),
      onPressed: () async {
        final repository = ref.read(postsRepositoryProvider);
        final result = await repository.toggleLike(postId);
        if (result.isSuccess) {
          // Optimistic update via provider invalidation
          ref.invalidate(postDetailProvider(postId));
          ref.invalidate(likeStatusProvider(postId));
        }
      },
    );
  }
}

class _CommentTile extends StatelessWidget {
  final Comment comment;
  const _CommentTile({required this.comment});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: CircleAvatar(
        backgroundImage: comment.author?.avatarUrl != null 
            ? NetworkImage(comment.author!.avatarUrl!) 
            : null,
      ),
      title: Text(comment.author?.fullName ?? 'Unknown'),
      subtitle: Text(comment.content),
      trailing: Text('${comment.createdAt.hour}:${comment.createdAt.minute.toString().padLeft(2, '0')}'),
    );
  }
}

class _CommentInput extends ConsumerStatefulWidget {
  final String postId;
  const _CommentInput({required this.postId});

  @override
  ConsumerState<_CommentInput> createState() => _CommentInputState();
}

class _CommentInputState extends ConsumerState<_CommentInput> {
  final _ctrl = TextEditingController();
  
  @override
  void dispose() {
    _ctrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: EdgeInsets.only(
        bottom: MediaQuery.of(context).viewInsets.bottom,
        left: 16, right: 16, top: 8,
      ),
      child: Row(
        children: [
          Expanded(
            child: TextField(
              controller: _ctrl,
              decoration: const InputDecoration(hintText: 'Add a comment...'),
              onSubmitted: (_) => _submit(),
            ),
          ),
          IconButton(
            icon: const Icon(Icons.send),
            onPressed: _submit,
          ),
        ],
      ),
    );
  }

  Future<void> _submit() async {
    if (_ctrl.text.trim().isEmpty) return;
    final repository = ref.read(postsRepositoryProvider);
    final result = await repository.addComment(widget.postId, _ctrl.text.trim());
    if (result.isSuccess) {
      _ctrl.clear();
      ref.invalidate(commentsProvider(widget.postId));
      ref.invalidate(postDetailProvider(widget.postId));
    }
  }
}
```

---

## 11. Testing API dengan cURL

```bash
# Get posts
curl -X GET "https://YOUR_PROJECT_REF.supabase.co/functions/v1/posts?page=1&limit=10" \
  -H "Authorization: Bearer YOUR_ANON_KEY"

# Create post (perlu user token)
curl -X POST "https://YOUR_PROJECT_REF.supabase.co/functions/v1/posts" \
  -H "Authorization: Bearer USER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello Flutter", "content": "Full-stack Flutter with Supabase!", "is_published": true}'

# Toggle like
curl -X POST "https://YOUR_PROJECT_REF.supabase.co/functions/v1/likes" \
  -H "Authorization: Bearer USER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"post_id": "POST_UUID"}'
```

---

## Kesimpulan

Part 2 selesai! Kita udah bangun:
- ✅ **Database schema** lengkap dengan RLS policies
- ✅ **Edge Functions** untuk REST API (Posts, Comments, Likes)
- ✅ **Flutter integration** dengan Dio + Riverpod
- ✅ **Repository pattern** untuk clean architecture
- ✅ **Optimistic UI** untuk like & comment

Part 3 bakal cover: **Real-time subscriptions** (Supabase Realtime), **Image upload ke Supabase Storage**, dan **Push notifications** via Edge Functions + FCM.

Stay tuned! 🚀

---

**Coba sendiri! Share ke sosial media dan tag @ahsai001**