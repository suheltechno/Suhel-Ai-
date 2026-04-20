<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Suhel AI - Smart Productivity Assistant</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    .hero-bg {
      background: linear-gradient(135deg, #6b21a8 0%, #4c1d95 50%, #312e81 100%);
      animation: gradientShift 15s ease infinite;
    }
    
    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .card-hover {
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .card-hover:hover {
      transform: translateY(-12px) scale(1.03);
      box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.25);
    }

    .btn-gradient {
      background: linear-gradient(90deg, #a855f7, #6366f1);
      transition: all 0.4s ease;
    }
    
    .btn-gradient:hover {
      background: linear-gradient(90deg, #6366f1, #a855f7);
      transform: scale(1.05);
      box-shadow: 0 10px 20px rgba(168, 85, 247, 0.4);
    }

    .feature-icon {
      transition: all 0.3s ease;
    }
    
    .card-hover:hover .feature-icon {
      transform: rotate(12deg) scale(1.15);
      color: #c026d3;
    }
  </style>
  
</head>
<body class="font-sans bg-gray-950 text-white">

  <!-- Navbar -->
  <nav class="bg-black/80 backdrop-blur-md sticky top-0 z-50 border-b border-purple-900">
    <div class="max-w-7xl mx-auto px-6 py-5 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <i class="fas fa-bolt text-purple-500 text-4xl"></i>
        <span class="text-3xl font-bold tracking-tight">Suhel AI</span>
      </div>
      <div class="hidden md:flex gap-8 text-gray-300">
        <a href="#" class="hover:text-purple-400 transition">Features</a>
        <a href="#" class="hover:text-purple-400 transition">How it Works</a>
        <a href="#" class="hover:text-purple-400 transition">Pricing</a>
      </div>
      <div class="flex gap-4">
        <button class="px-6 py-2.5 text-gray-300 hover:bg-white/10 rounded-2xl transition">Log in</button>
        <button class="btn-gradient px-8 py-2.5 rounded-2xl font-semibold">Get Started Free</button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section class="hero-bg py-28">
    <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <h1 class="text-5xl md:text-7xl font-bold leading-tight mb-6">
          Focus Better.<br>
          Achieve More.<br>
          <span class="text-purple-300">Powered by Suhel AI</span>
        </h1>
        <p class="text-xl text-purple-200 mb-10 max-w-lg">
          Intelligent AI assistant that understands your work style, blocks distractions, 
          and helps you stay in deep focus mode automatically.
        </p>
        <div class="flex flex-wrap gap-5">
          <button onclick="alert('Redirecting to signup... (Demo for assignment)')" 
                  class="btn-gradient px-10 py-5 text-lg font-semibold rounded-3xl">
            Start Free Trial
          </button>
          <button class="px-10 py-5 border-2 border-white/70 hover:border-white rounded-3xl text-lg font-medium transition">
            Watch Demo
          </button>
        </div>
        <div class="mt-12 flex items-center gap-8 text-sm text-purple-200">
          <div>✅ Used by 12,000+ students & professionals</div>
        </div>
      </div>
      <div class="hidden md:block relative">
        <img src="https://picsum.photos/id/1015/620/520" alt="Suhel AI Dashboard" 
             class="rounded-3xl shadow-2xl border border-purple-400/30">
        <div class="absolute -bottom-6 -left-6 bg-black/80 backdrop-blur p-5 rounded-2xl border border-purple-500/50">
          <p class="text-green-400 text-sm">● Focus Mode Active</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Features -->
  <section class="py-24 bg-gray-900">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-bold mb-4">Supercharged Features</h2>
        <p class="text-purple-300 text-lg">Built to make you 3x more productive</p>
      </div>
      
      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">🧠</div>
          <h3 class="text-2xl font-semibold mb-3">AI Task Intelligence</h3>
          <p class="text-gray-400">Automatically prioritizes your tasks using smart AI based on deadlines, energy levels & goals.</p>
        </div>
        
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">🚫</div>
          <h3 class="text-2xl font-semibold mb-3">Smart Distraction Shield</h3>
          <p class="text-gray-400">Blocks social media, notifications & time-wasting sites during your focus hours.</p>
        </div>
        
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">📈</div>
          <h3 class="text-2xl font-semibold mb-3">Deep Insights</h3>
          <p class="text-gray-400">Weekly AI reports with personalized tips to improve your productivity habits.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- How it Works -->
  <section class="py-24 bg-black">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-bold">Simple. Powerful. Effective.</h2>
      </div>
      <div class="grid md:grid-cols-3 gap-12">
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">1</div>
          <h3 class="text-2xl font-semibold mb-3">Connect Your Tools</h3>
          <p class="text-gray-400">Link calendar, todo apps & notes in seconds.</p>
        </div>
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">2</div>
          <h3 class="text-2xl font-semibold mb-3">Tell Suhel AI</h3>
          <p class="text-gray-400">Share your goals for the day or week.</p>
        </div>
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">3</div>
          <h3 class="text-2xl font-semibold mb-3">Stay in Flow</h3>
          <p class="text-gray-400">AI handles everything else — you just focus.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Final CTA -->
  <section class="py-28 bg-gradient-to-r from-purple-700 to-indigo-700 text-center">
    <div class="max-w-3xl mx-auto px-6">
      <h2 class="text-5xl font-bold mb-6">Ready to Level Up Your Focus?</h2>
      <p class="text-xl text-purple-200 mb-10">Join the productivity revolution. No credit card needed.</p>
      
      <button onclick="alert('Thank you! Assignment submitted successfully by Suhel Choudhary 🚀')" 
              class="btn-gradient px-16 py-6 text-2xl font-bold rounded-3xl">
        Start Free with Suhel AI
      </button>
      
      <p class="mt-10 text-sm text-purple-300">
        Created by <span class="font-semibold text-white">Suhel Choudhary</span> • For Skill Guru Internship Assignment<br>
        Submission Deadline: 24 April 2026
      </p>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-black py-10 text-center text-gray-500 text-sm">
    <p>© 2026 Suhel AI • Fictional Product for Demo Purpose</p>
    <p class="mt-2">Created with ❤️ by <span class="text-purple-400 font-medium">Suhel Choudhary</span></p>
  </footer>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Suhel AI - Smart Productivity Assistant</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    .hero-bg {
      background: linear-gradient(135deg, #6b21a8 0%, #4c1d95 50%, #312e81 100%);
      animation: gradientShift 15s ease infinite;
    }
    
    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .card-hover {
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .card-hover:hover {
      transform: translateY(-12px) scale(1.03);
      box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.25);
    }

    .btn-gradient {
      background: linear-gradient(90deg, #a855f7, #6366f1);
      transition: all 0.4s ease;
    }
    
    .btn-gradient:hover {
      background: linear-gradient(90deg, #6366f1, #a855f7);
      transform: scale(1.05);
      box-shadow: 0 10px 20px rgba(168, 85, 247, 0.4);
    }

    .feature-icon {
      transition: all 0.3s ease;
    }
    
    .card-hover:hover .feature-icon {
      transform: rotate(12deg) scale(1.15);
      color: #c026d3;
    }
  </style>
</head>
<body class="font-sans bg-gray-950 text-white">

  <!-- Navbar -->
  <nav class="bg-black/80 backdrop-blur-md sticky top-0 z-50 border-b border-purple-900">
    <div class="max-w-7xl mx-auto px-6 py-5 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <i class="fas fa-bolt text-purple-500 text-4xl"></i>
        <span class="text-3xl font-bold tracking-tight">Suhel AI</span>
      </div>
      <div class="hidden md:flex gap-8 text-gray-300">
        <a href="#" class="hover:text-purple-400 transition">Features</a>
        <a href="#" class="hover:text-purple-400 transition">How it Works</a>
        <a href="#" class="hover:text-purple-400 transition">Pricing</a>
      </div>
      <div class="flex gap-4">
        <button class="px-6 py-2.5 text-gray-300 hover:bg-white/10 rounded-2xl transition">Log in</button>
        <button class="btn-gradient px-8 py-2.5 rounded-2xl font-semibold">Get Started Free</button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section class="hero-bg py-28">
    <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <h1 class="text-5xl md:text-7xl font-bold leading-tight mb-6">
          Focus Better.<br>
          Achieve More.<br>
          <span class="text-purple-300">Powered by Suhel AI</span>
        </h1>
        <p class="text-xl text-purple-200 mb-10 max-w-lg">
          Intelligent AI assistant that understands your work style, blocks distractions, 
          and helps you stay in deep focus mode automatically.
        </p>
        <div class="flex flex-wrap gap-5">
          <button onclick="alert('Redirecting to signup... (Demo for assignment)')" 
                  class="btn-gradient px-10 py-5 text-lg font-semibold rounded-3xl">
            Start Free Trial
          </button>
          <button class="px-10 py-5 border-2 border-white/70 hover:border-white rounded-3xl text-lg font-medium transition">
            Watch Demo
          </button>
        </div>
        <div class="mt-12 flex items-center gap-8 text-sm text-purple-200">
          <div>✅ Used by 12,000+ students & professionals</div>
        </div>
      </div>
      <div class="hidden md:block relative">
        <img src="https://picsum.photos/id/1015/620/520" alt="Suhel AI Dashboard" 
             class="rounded-3xl shadow-2xl border border-purple-400/30">
        <div class="absolute -bottom-6 -left-6 bg-black/80 backdrop-blur p-5 rounded-2xl border border-purple-500/50">
          <p class="text-green-400 text-sm">● Focus Mode Active</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Features -->
  <section class="py-24 bg-gray-900">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-bold mb-4">Supercharged Features</h2>
        <p class="text-purple-300 text-lg">Built to make you 3x more productive</p>
      </div>
      
      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">🧠</div>
          <h3 class="text-2xl font-semibold mb-3">AI Task Intelligence</h3>
          <p class="text-gray-400">Automatically prioritizes your tasks using smart AI based on deadlines, energy levels & goals.</p>
        </div>
        
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">🚫</div>
          <h3 class="text-2xl font-semibold mb-3">Smart Distraction Shield</h3>
          <p class="text-gray-400">Blocks social media, notifications & time-wasting sites during your focus hours.</p>
        </div>
        
        <div class="bg-gray-800/70 p-8 rounded-3xl card-hover border border-purple-900/50">
          <div class="feature-icon w-16 h-16 bg-purple-900/50 text-purple-400 rounded-2xl flex items-center justify-center text-4xl mb-6">📈</div>
          <h3 class="text-2xl font-semibold mb-3">Deep Insights</h3>
          <p class="text-gray-400">Weekly AI reports with personalized tips to improve your productivity habits.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- How it Works -->
  <section class="py-24 bg-black">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-bold">Simple. Powerful. Effective.</h2>
      </div>
      <div class="grid md:grid-cols-3 gap-12">
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">1</div>
          <h3 class="text-2xl font-semibold mb-3">Connect Your Tools</h3>
          <p class="text-gray-400">Link calendar, todo apps & notes in seconds.</p>
        </div>
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">2</div>
          <h3 class="text-2xl font-semibold mb-3">Tell Suhel AI</h3>
          <p class="text-gray-400">Share your goals for the day or week.</p>
        </div>
        <div class="text-center">
          <div class="mx-auto w-20 h-20 bg-gradient-to-br from-purple-600 to-indigo-600 rounded-3xl flex items-center justify-center text-5xl mb-6 shadow-lg">3</div>
          <h3 class="text-2xl font-semibold mb-3">Stay in Flow</h3>
          <p class="text-gray-400">AI handles everything else — you just focus.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Final CTA -->
  <section class="py-28 bg-gradient-to-r from-purple-700 to-indigo-700 text-center">
    <div class="max-w-3xl mx-auto px-6">
      <h2 class="text-5xl font-bold mb-6">Ready to Level Up Your Focus?</h2>
      <p class="text-xl text-purple-200 mb-10">Join the productivity revolution. No credit card needed.</p>
      
      <button onclick="alert('Thank you! Assignment submitted successfully by Suhel Choudhary 🚀')" 
              class="btn-gradient px-16 py-6 text-2xl font-bold rounded-3xl">
        Start Free with Suhel AI
      </button>
      
      <p class="mt-10 text-sm text-purple-300">
        Created by <span class="font-semibold text-white">Suhel Choudhary</span> • For Skill Guru Internship Assignment<br>
        Submission Deadline: 24 April 2026
      </p>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-black py-10 text-center text-gray-500 text-sm">
    <p>© 2026 Suhel AI • Fictional Product for Demo Purpose</p>
    <p class="mt-2">Created with ❤️ by <span class="text-purple-400 font-medium">Suhel Choudhary</span></p>
  </footer>

</body>
</html>
