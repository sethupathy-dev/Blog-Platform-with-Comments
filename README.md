# Blog-Platform-with-Comments
// ==========================================
// 1. BACKEND: server.js
// Setup: npm init -y && npm install express mongoose cors dotenv bcryptjs jsonwebtoken
// ==========================================

const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
require('dotenv').config();

const app = express();
app.use(express.json());
app.use(cors());

const JWT_SECRET = process.env.JWT_SECRET || 'blogsecretkey';
const MONGO_URI = process.env.MONGO_URI || 'mongodb://127.0.0.1:27017/blogplatform';

// --- Auth Middleware ---
const verifyToken = (req, res, next) => {
  const token = req.header('Authorization')?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Access denied' });
  try {
    req.user = jwt.verify(token, JWT_SECRET);
    next();
  } catch (err) {
    res.status(400).json({ error: 'Invalid token' });
  }
};

// --- Schemas & Models ---
const User = mongoose.model('User', new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, unique: true, required: true },
  password: { type: String, required: true }
}));

const CommentSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  content: { type: String, required: true }
}, { timestamps: true });

const PostSchema = new mongoose.Schema({
  title: { type: String, required: true },
  content: { type: String, required: true },
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  comments: [CommentSchema]
}, { timestamps: true });

const Post = mongoose.model('Post', PostSchema);

// --- Auth Routes ---
app.post('/api/auth/register', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    const existing = await User.findOne({ email });
    if (existing) return res.status(400).json({ error: 'Email already exists' });

    const hashedPassword = await bcrypt.hash(password, 10);
    const user = new User({ name, email, password: hashedPassword });
    await user.save();
    res.status(201).json({ message: 'User registered' });
  } catch (err) {
    res.status(500).json({ error: 'Registration failed' });
  }
});

app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    if (!user || !(await bcrypt.compare(password, user.password))) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    const token = jwt.sign({ userId: user._id, name: user.name }, JWT_SECRET);
    res.json({ token, user: { id: user._id, name: user.name } });
  } catch (err) {
    res.status(500).json({ error: 'Login failed' });
  }
});

// --- Blog Post Routes ---
app.get('/api/posts', async (req, res) => {
  const posts = await Post.find()
    .populate('author', 'name')
    .populate('comments.user', 'name')
    .sort({ createdAt: -1 });
  res.json(posts);
});

app.post('/api/posts', verifyToken, async (req, res) => {
  try {
    const { title, content } = req.body;
    const post = new Post({ title, content, author: req.user.userId });
    await post.save();
    res.status(201).json(post);
  } catch (err) {
    res.status(400).json({ error: 'Could not create post' });
  }
});

app.delete('/api/posts/:id', verifyToken, async (req, res) => {
  const post = await Post.findOneAndDelete({ _id: req.params.id, author: req.user.userId });
  if (!post) return res.status(403).json({ error: 'Unauthorized or post not found' });
  res.json({ message: 'Post deleted' });
});

// --- Comment Routes ---
app.post('/api/posts/:id/comments', verifyToken, async (req, res) => {
  try {
    const { content } = req.body;
    const post = await Post.findById(req.params.id);
    if (!post) return res.status(404).json({ error: 'Post not found' });

    post.comments.push({ user: req.user.userId, content });
    await post.save();
    res.status(201).json(post);
  } catch (err) {
    res.status(400).json({ error: 'Failed to add comment' });
  }
});

mongoose.connect(MONGO_URI)
  .then(() => app.listen(5000, () => console.log('Blog API running on port 5000')))
  .catch(err => console.error(err));


// ==========================================
// 2. FRONTEND: App.jsx (React)
// Setup: npm create vite@latest frontend -- --template react && cd frontend && npm i
// ==========================================

import React, { useState, useEffect } from 'react';

export default function App() {
  const [token, setToken] = useState(localStorage.getItem('token') || '');
  const [user, setUser] = useState(JSON.parse(localStorage.getItem('user') || '{}'));
  const [posts, setPosts] = useState([]);
  
  // Forms
  const [isRegister, setIsRegister] = useState(false);
  const [authForm, setAuthForm] = useState({ name: '', email: '', password: '' });
  const [newPost, setNewPost] = useState({ title: '', content: '' });
  const [commentInput, setCommentInput] = useState({});

  const API_URL = 'http://localhost:5000/api';

  useEffect(() => {
    fetchPosts();
  }, []);

  const fetchPosts = async () => {
    const res = await fetch(`${API_URL}/posts`);
    const data = await res.json();
    setPosts(data);
  };

  const handleAuth = async (e) => {
    e.preventDefault();
    const endpoint = isRegister ? '/auth/register' : '/auth/login';
    const res = await fetch(`${API_URL}${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(authForm)
    });
    const data = await res.json();
    if (res.ok) {
      if (!isRegister) {
        localStorage.setItem('token', data.token);
        localStorage.setItem('user', JSON.stringify(data.user));
        setToken(data.token);
        setUser(data.user);
      } else {
        alert('Registered! Please log in.');
        setIsRegister(false);
      }
    } else alert(data.error);
  };

  const createPost = async (e) => {
    e.preventDefault();
    const res = await fetch(`${API_URL}/posts`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${token}`
      },
      body: JSON.stringify(newPost)
    });
    if (res.ok) {
      setNewPost({ title: '', content: '' });
      fetchPosts();
    }
  };

  const deletePost = async (id) => {
    const res = await fetch(`${API_URL}/posts/${id}`, {
      method: 'DELETE',
      headers: { Authorization: `Bearer ${token}` }
    });
    if (res.ok) fetchPosts();
    else alert('Unable to delete post.');
  };

  const addComment = async (postId) => {
    const content = commentInput[postId];
    if (!content) return;

    const res = await fetch(`${API_URL}/posts/${postId}/comments`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${token}`
      },
      body: JSON.stringify({ content })
    });

    if (res.ok) {
      setCommentInput({ ...commentInput, [postId]: '' });
      fetchPosts();
    }
  };

  const logout = () => {
    localStorage.clear();
    setToken('');
    setUser({});
  };

  if (!token) {
    return (
      <div style={{ maxWidth: '400px', margin: '50px auto', fontFamily: 'sans-serif', padding: '20px' }}>
        <h2>{isRegister ? 'Register' : 'Login'}</h2>
        <form onSubmit={handleAuth} style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>
          {isRegister && (
            <input 
              placeholder="Name" 
              value={authForm.name} 
              onChange={e => setAuthForm({...authForm, name: e.target.value})} 
              required 
            />
          )}
          <input 
            type="email" 
            placeholder="Email" 
            value={authForm.email} 
            onChange={e => setAuthForm({...authForm, email: e.target.value})} 
            required 
          />
          <input 
            type="password" 
            placeholder="Password" 
            value={authForm.password} 
            onChange={e => setAuthForm({...authForm, password: e.target.value})} 
            required 
          />
          <button type="submit">{isRegister ? 'Sign Up' : 'Sign In'}</button>
        </form>
        <button style={{ marginTop: '10px' }} onClick={() => setIsRegister(!isRegister)}>
          Switch to {isRegister ? 'Login' : 'Register'}
        </button>
      </div>
    );
  }

  return (
    <div style={{ maxWidth: '700px', margin: '20px auto', fontFamily: 'sans-serif', padding: '20px' }}>
      <header style={{ display: 'flex', justifyContent: 'space-between', borderBottom: '1px solid #ccc', pb: '10px' }}>
        <span>Welcome, <strong>{user.name}</strong></span>
        <button onClick={logout}>Logout</button>
      </header>

      {/* Create Post Section */}
      <div style={{ marginTop: '20px', padding: '15px', border: '1px solid #ddd', borderRadius: '5px' }}>
        <h3>Create a Blog Post</h3>
        <form onSubmit={createPost} style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>
          <input 
            placeholder="Post Title" 
            value={newPost.title} 
            onChange={e => setNewPost({...newPost, title: e.target.value})} 
            required 
          />
          <textarea 
            rows="4" 
            placeholder="Write your content..." 
            value={newPost.content} 
            onChange={e => setNewPost({...newPost, content: e.target.value})} 
            required 
          />
          <button type="submit">Publish</button>
        </form>
      </div>

      {/* Feed */}
      <h2 style={{ marginTop: '30px' }}>Recent Posts</h2>
      {posts.map(post => (
        <article key={post._id} style={{ border: '1px solid #eee', padding: '15px', margin: '15px 0', borderRadius: '5px' }}>
          <div style={{ display: 'flex', justifyContent: 'space-between' }}>
            <h3>{post.title}</h3>
            {post.author?._id === user.id && (
              <button onClick={() => deletePost(post._id)} style={{ color: 'red' }}>Delete</button>
            )}
          </div>
          <small>By {post.author?.name || 'Unknown'} on {new Date(post.createdAt).toLocaleDateString()}</small>
          <p style={{ marginTop: '10px' }}>{post.content}</p>

          {/* Comments Section */}
          <div style={{ marginTop: '20px', backgroundColor: '#f9f9f9', padding: '10px', borderRadius: '5px' }}>
            <h4>Comments ({post.comments.length})</h4>
            <div style={{ display: 'flex', gap: '10px', marginBottom: '10px' }}>
              <input 
                style={{ flex: 1 }} 
                placeholder="Write a comment..." 
                value={commentInput[post._id] || ''} 
                onChange={e => setCommentInput({ ...commentInput, [post._id]: e.target.value })} 
              />
              <button onClick={() => addComment(post._id)}>Comment</button>
            </div>
            
            {post.comments.map(comment => (
              <div key={comment._id} style={{ borderBottom: '1px solid #ddd', padding: '5px 0' }}>
                <small><strong>{comment.user?.name || 'Anonymous'}:</strong></small>
                <p style={{ margin: '2px 0' }}>{comment.content}</p>
              </div>
            ))}
          </div>
        </article>
      ))}
    </div>
  );
}
