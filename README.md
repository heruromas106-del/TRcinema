# TRcinema
Its a wibsite for you watch a video anime or anything 
<!DOCTYPE html>
<html lang="id" class="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tr Cinema — Streaming Sinematik & Portal Kreator</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://unpkg.com/lucide@0.468.0/dist/umd/lucide.min.js"></script>
<script src="https://accounts.google.com/gsi/client" async defer></script>
<script>
tailwind.config={darkMode:'class',theme:{extend:{fontFamily:{sans:['Inter','sans-serif']},colors:{cinema:{950:'#07080b',900:'#0d0f14',800:'#151922',700:'#1e2433',accent:'#e11d48',gold:'#f59e0b'}}}}}
</script>
<style type="text/tailwindcss">
@layer components{
.inp{@apply w-full px-4 py-2.5 rounded-xl bg-cinema-800 border border-cinema-700 text-sm focus:outline-none focus:border-cinema-accent}
.btn{@apply px-5 py-2.5 rounded-xl bg-cinema-accent hover:bg-rose-600 text-white text-sm font-semibold transition inline-flex items-center justify-center gap-2}
.btn2{@apply px-4 py-2 rounded-lg bg-cinema-800 hover:bg-cinema-700 text-gray-300 text-sm font-semibold transition}
.btn-on{@apply px-4 py-2 rounded-lg bg-cinema-accent text-white text-sm font-semibold}
.nav{@apply px-4 py-2 rounded-lg text-sm font-medium text-gray-300 hover:text-white hover:bg-cinema-800 transition}
.sec{@apply max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12}
.panel{@apply rounded-3xl bg-cinema-900 border border-cinema-800 p-6 sm:p-10}
.box{@apply rounded-2xl bg-cinema-950 border border-cinema-800 p-5}
.lbl{@apply text-xs text-gray-400 mb-1 block}
.mini{@apply px-3 py-1.5 rounded-lg text-xs font-semibold transition}
.del{@apply mini bg-rose-500/20 text-rose-400 hover:bg-rose-500/30}
.avatar{@apply w-9 h-9 shrink-0 rounded-full bg-gradient-to-br from-cinema-accent to-cinema-gold flex items-center justify-center text-sm font-bold}
}
</style>
<style>
body{background:#07080b;color:#f3f4f6;overflow-x:hidden}
::-webkit-scrollbar{width:8px;height:8px}::-webkit-scrollbar-track{background:#0d0f14}
::-webkit-scrollbar-thumb{background:#1e2433;border-radius:4px}::-webkit-scrollbar-thumb:hover{background:#e11d48}
.glass{background:rgba(13,15,20,.75);backdrop-filter:blur(12px)}
.vthumb{transition:transform .4s ease}.vcard:hover .vthumb{transform:scale(1.05)}
@keyframes up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
.fade{animation:up .35s ease-out both}
input[type=range].vol{-webkit-appearance:none;appearance:none;height:4px;border-radius:999px;background:#1e2433;outline:none}
input[type=range].vol::-webkit-slider-thumb{-webkit-appearance:none;width:14px;height:14px;border-radius:50%;background:#e11d48;cursor:pointer;border:2px solid #07080b}
input[type=range].vol::-moz-range-thumb{width:14px;height:14px;border-radius:50%;background:#e11d48;cursor:pointer;border:2px solid #07080b}
:focus-visible{outline:2px solid #f59e0b;outline-offset:2px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body class="font-sans antialiased">

<header class="sticky top-0 z-50 glass border-b border-cinema-800">
 <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
  <div class="flex items-center justify-between h-16">
   <a href="#" class="flex items-center gap-2 select-none">
    <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-cinema-accent to-cinema-gold flex items-center justify-center"><i data-lucide="film" class="w-5 h-5 text-white"></i></div>
    <span class="text-xl font-extrabold tracking-tight">Tr<span class="text-cinema-accent">Cinema</span></span>
   </a>
   <nav class="hidden md:flex items-center gap-1">
    <a href="#videos" class="nav">Video</a><a href="#community" class="nav">Komunitas</a><a href="#comments" class="nav">Komentar</a>
    <a href="#ownerPanel" class="nav owner-link hidden !text-cinema-gold">Owner Panel</a>
   </nav>
   <div class="flex items-center gap-2">
    <div id="userArea" class="hidden items-center gap-2">
     <div id="us
