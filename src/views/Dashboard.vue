<template>
  <div class="w-full max-w-5xl mx-auto">
    <!-- Header -->
    <div class="text-center mb-6 md:mb-8">
      <h1 class="text-2xl md:text-4xl font-extrabold text-white tracking-tight mb-2">Viral Video Generator</h1>
      <p class="text-xs md:text-sm text-gray-400">Mode Acak, Berurutan & Terhubung Langsung ke Bunny.net</p>
    </div>

    <!-- Main Card -->
    <div class="bg-[#151b28] border border-gray-700/50 rounded-xl p-4 md:p-6 shadow-2xl relative">
      <!-- Card Header -->
      <div class="flex flex-col md:flex-row items-start md:items-center justify-between border-b border-gray-700/50 pb-4 mb-6 gap-4 md:gap-0">
        <div class="flex items-center space-x-2 text-gray-200 w-full md:w-auto">
          <svg xmlns="http://www.w3.org/.w3.org/2000/svg" class="h-5 w-5 text-gray-400" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd" />
          </svg>
          <h2 class="text-lg font-bold">Pengaturan</h2>
        </div>
      </div>

      <!-- Form Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
        <!-- Domain Input -->
        <div class="space-y-2">
          <label class="block text-xs font-bold text-gray-400 tracking-wider uppercase">Domain (Tanpa https://)</label>
          <div class="relative">
            <input v-model="form.domain" type="text" placeholder="videxy.cam" class="w-full bg-[#0d131f] border border-gray-700 text-gray-200 text-sm rounded-md px-4 py-2.5 focus:outline-none focus:ring-1 focus:ring-blue-500 focus:border-blue-500">
            <button v-if="form.domain" @click="form.domain = ''" class="absolute inset-y-0 right-0 pr-3 flex items-center text-gray-500 hover:text-gray-300 cursor-pointer">
              <svg xmlns="http://www.w3.org/.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd" />
              </svg>
            </button>
          </div>
        </div>

        <!-- Format Path -->
        <div class="space-y-2">
          <label class="block text-xs font-bold text-gray-400 tracking-wider uppercase">Format Path URL</label>
          <select v-model="form.pathFormat" class="w-full bg-[#0d131f] border border-gray-700 text-gray-200 text-sm rounded-md px-4 py-2.5 focus:outline-none focus:ring-1 focus:ring-blue-500 focus:border-blue-500 appearance-none">
            <option value="/?v=">Query Parameter (domain.com/?v=video-1) - AMAN UNTUK GITHUB</option>
            <option value="/#/">Hash Parameter (domain.com/#/video-1) - AMAN UNTUK GITHUB</option>
            <option value="/video/">Path /video/ (Bukan untuk Github)</option>
            <option value="/amplify_video/">Path /amplify_video/ (Bukan untuk Github)</option>
          </select>
        </div>

        <!-- Format Model Posting -->
        <div class="space-y-2">
          <label class="block text-xs font-bold text-gray-400 tracking-wider uppercase">Format Model Posting</label>
          <select v-model="form.postModel" class="w-full bg-[#0d131f] border border-gray-700 text-gray-200 text-sm rounded-md px-4 py-2.5 focus:outline-none focus:ring-1 focus:ring-blue-500 focus:border-blue-500 appearance-none">
            <option value="model1">Model 1 (Hanya Banyak Link Baris Baru)</option>
            <option value="model2">Model 2 (Judul Video + Link Baris Baru)</option>
            <option value="model3">Model 3 (HTML Format &lt;a href="..."&gt;)</option>
          </select>
        </div>

        <!-- Jumlah Generate -->
        <div class="space-y-2">
          <label class="block text-xs font-bold text-gray-400 tracking-wider uppercase">Jumlah Generate</label>
          <div class="flex items-center space-x-4 h-[42px]">
            <input v-model="form.count" type="range" min="1" max="100" class="flex-grow h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-blue-500">
            <div class="bg-[#0d131f] border border-gray-700 px-3 py-1.5 rounded-md text-sm w-16 text-center font-mono">
              {{ form.count }}
            </div>
          </div>
        </div>
      </div>

      <!-- Metode Ambil Video -->
      <div class="space-y-2 mb-8">
        <label class="block text-[10px] md:text-xs font-bold text-gray-400 tracking-wider uppercase">Metode Ambil Video</label>
        <div class="flex flex-col sm:flex-row items-start sm:items-center gap-3 sm:gap-6 bg-[#0d131f] border border-gray-700 p-3 rounded-md">
          <label class="flex items-center space-x-2 cursor-pointer">
            <input type="radio" v-model="form.method" value="acak" class="w-4 h-4 text-blue-500 bg-gray-700 border-gray-600 focus:ring-blue-500 focus:ring-offset-gray-800">
            <span class="text-xs md:text-sm">Acak</span>
          </label>
          <label class="flex items-center space-x-2 cursor-pointer">
            <input type="radio" v-model="form.method" value="berurutan" class="w-4 h-4 text-blue-500 bg-gray-700 border-gray-600 focus:ring-blue-500 focus:ring-offset-gray-800">
            <span class="text-xs md:text-sm">Berurutan Terbaru</span>
          </label>
          <span class="text-[10px] md:text-xs text-gray-500 sm:ml-auto w-full sm:w-auto text-left sm:text-right pt-2 sm:pt-0 border-t sm:border-t-0 border-gray-700">Database Server: {{ videos.length }} Video</span>
        </div>
      </div>

      <!-- Generate Button -->
      <div class="flex justify-center -mb-10 md:-mb-12 relative z-10">
        <button @click="generateLinks" class="flex items-center justify-center space-x-2 bg-gradient-to-r from-slate-600 to-slate-700 hover:from-slate-500 hover:to-slate-600 border border-slate-500 shadow-xl px-6 md:px-8 py-3 rounded-full text-white text-sm md:text-base font-bold tracking-wide transition-all transform hover:scale-105 w-11/12 md:w-auto cursor-pointer">
          <svg xmlns="http://www.w3.org/.w3.org/2000/svg" class="h-5 w-5 text-yellow-400" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M11.3 1.046A1 1 0 0112 2v5h4a1 1 0 01.82 1.573l-7 10A1 1 0 018 18v-5H4a1 1 0 01-.82-1.573l7-10a1 1 0 011.12-.38z" clip-rule="evenodd" />
          </svg>
          <span>GENERATE LINK VIRAL</span>
        </button>
      </div>
    </div>

    <!-- Output Box (Muncul Jika Ada Hasil) -->
    <div v-if="generatedText" class="mt-14 md:mt-16 bg-[#151b28] border border-gray-700/50 rounded-xl p-4 md:p-6 shadow-2xl relative">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Kolom 1: Teks Link -->
        <div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-sm font-bold text-gray-300">Hasil Generate ({{ form.count }} Link)</h3>
            <button @click="copyToClipboard" :class="copyBtnText === 'Copy All' ? 'bg-blue-600 hover:bg-blue-500' : 'bg-green-600 hover:bg-green-500'" class="text-xs text-white px-3 py-1 rounded transition min-w-[80px] text-center cursor-pointer">{{ copyBtnText }}</button>
          </div>
          <textarea v-model="generatedText" readonly rows="14" class="w-full bg-[#0d131f] border border-gray-700 text-gray-300 text-sm font-mono rounded-md p-4 focus:outline-none scrollbar-thin scrollbar-thumb-gray-600 scrollbar-track-gray-800"></textarea>
        </div>

        <!-- Kolom 2: Kode Akses -->
        <div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-sm font-bold text-gray-300 flex items-center space-x-2">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-yellow-400" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M18 8a6 6 0 01-7.743 5.743L10 14l-1 1-1 1H6v2H2v-4l4.257-4.257A6 6 0 1118 8zm-6-4a1 1 0 100 2 2 2 0 012 2 1 1 0 102 0 4 4 0 00-4-4z" clip-rule="evenodd" />
              </svg>
              <span>Kode Akses</span>
            </h3>
            <button @click="copyAllCodes" :class="copyCodeBtnText === 'Copy All' ? 'bg-purple-600 hover:bg-purple-500' : 'bg-green-600 hover:bg-green-500'" class="text-xs text-white px-3 py-1 rounded transition min-w-[80px] text-center cursor-pointer">{{ copyCodeBtnText }}</button>
          </div>
          <div class="bg-[#0d131f] border border-gray-700 rounded-md p-3 h-[310px] overflow-y-auto scrollbar-thin scrollbar-thumb-gray-600 scrollbar-track-[#0d131f] space-y-2">
            <div v-for="(item, index) in generatedCodes" :key="index" class="flex items-center justify-between bg-[#151b28] border border-gray-700/50 rounded-lg px-3 py-2.5 hover:border-purple-500/30 transition-colors group">
              <div class="flex-1 min-w-0">
                <p class="text-[11px] text-gray-500 truncate leading-tight mb-0.5">{{ item.title }}</p>
                <span class="text-lg font-mono font-bold tracking-[0.25em] text-purple-400">{{ item.code }}</span>
              </div>
              <button @click="copySingleCode(item.code, index)" class="ml-3 flex-shrink-0 p-1.5 rounded-md hover:bg-purple-500/20 text-gray-500 hover:text-purple-400 transition-all cursor-pointer" :title="'Copy ' + item.code">
                <svg v-if="copiedIndex !== index" xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-green-400" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
            <div v-if="generatedCodes.length === 0 || generatedCodes.every(c => !c.code)" class="flex flex-col items-center justify-center h-full text-center py-8">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-gray-600 mb-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.964-.833-2.732 0L4.082 16.5c-.77.833.192 2.5 1.732 2.5z" />
              </svg>
              <p class="text-xs text-gray-500">Belum ada kode. Jalankan <strong class="text-gray-400">POST /api/generate-codes</strong> terlebih dahulu.</p>
            </div>
          </div>
        </div>

        <!-- Kolom 3: Thumbnails -->
        <div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-sm font-bold text-gray-300">Thumbnails</h3>
          </div>
          <div class="grid grid-cols-2 gap-4 h-[310px] overflow-y-auto scrollbar-thin scrollbar-thumb-gray-600 scrollbar-track-[#0d131f] pr-2">
            <div v-for="vid in generatedVideos" :key="vid.id" class="bg-[#0d131f] rounded-lg border border-gray-700 overflow-hidden flex flex-col">
              <div @click="downloadThumbnail(vid)" class="w-full relative pt-[56.25%] bg-black cursor-pointer group" title="Klik untuk Download Foto">
                <img :src="vid.storage_type === 'r2' ? `https://pub-1880d72cd0f343999d3197d949ff8213.r2.dev/${vid.slug}/thumbnail.jpg` : `https://vz-80a83061-403.b-cdn.net/${vid.bunny_id}/thumbnail.jpg`" class="absolute top-0 left-0 w-full h-full object-cover group-hover:opacity-60 transition-opacity duration-300" :alt="vid.title">
                
                <!-- Icon Download Muncul Saat Hover -->
                <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none">
                  <div class="bg-indigo-600/90 text-white p-2 rounded-full shadow-lg transform scale-90 group-hover:scale-100 transition-transform duration-300">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 20 20" fill="currentColor">
                      <path fill-rule="evenodd" d="M3 17a1 1 0 011-1h12a1 1 0 110 2H4a1 1 0 01-1-1zm3.293-7.707a1 1 0 011.414 0L9 10.586V3a1 1 0 112 0v7.586l1.293-1.293a1 1 0 111.414 1.414l-3 3a1 1 0 01-1.414 0l-3-3a1 1 0 010-1.414z" clip-rule="evenodd" />
                    </svg>
                  </div>
                </div>
              </div>
              <div class="p-3">
                <p class="text-[11px] text-gray-300 line-clamp-2 leading-snug" :title="vid.title">{{ vid.title }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://api.getfiles.my.id',
  // baseURL: 'http://localhost/getfiles-api',
  headers: {
    'Accept': 'application/json',
    'Content-Type': 'application/json'
  }
})

// States
const videos = ref([])
const syncing = ref(false)
const generatedText = ref('')
const copyBtnText = ref('Copy All')
const copyCodeBtnText = ref('Copy All')
const copiedIndex = ref(-1)
const generatedVideos = ref([])
const generatedCodes = ref([])
const currentIndex = ref(0)

const form = ref({
  domain: 'domain_anda.com',
  pathFormat: '/?v=',
  postModel: 'model2',
  count: 5,
  method: 'acak'
})

// Ambil semua video dari backend
const fetchVideos = async () => {
  try {
    const res = await api.get('/generator')
    if (res.data.success) {
      videos.value = res.data.data
    }
  } catch (error) {
    console.error('Error fetching videos:', error)
  }
}

// Sync dari Bunny
const syncBunny = async () => {
  syncing.value = true
  try {
    const res = await api.post('/sync-bunny')
    alert(res.data.message)
    await fetchVideos()
  } catch (error) {
    alert('Failed to sync. Server error or API not reachable.')
  } finally {
    syncing.value = false
  }
}

// Proses pembuatan teks link (Frontend Only)
const generateLinks = () => {
  if (videos.value.length === 0) {
    alert('Database kosong! Klik SYNC DARI BUNNY terlebih dahulu.')
    return
  }

  // Clone array agar tidak mengubah aslinya
  let pool = [...videos.value]

  const count = parseInt(form.value.count, 10) || 5
  let selected = []

  // Acak atau Berurutan
  if (form.value.method === 'acak') {
    pool = pool.sort(() => 0.5 - Math.random())
    selected = pool.slice(0, count)
  } else {
    // Berurutan: Lanjutkan dari index sebelumnya
    const start = currentIndex.value
    let end = start + count
    selected = pool.slice(start, end)
    
    // Jika data tidak cukup di ujung array, ambil sisanya dari awal
    if (selected.length < count) {
      const diff = count - selected.length
      selected = [...selected, ...pool.slice(0, diff)]
      currentIndex.value = diff
    } else {
      currentIndex.value = end
    }
    
    // Reset index jika sudah melebihi batas array
    if (currentIndex.value >= pool.length) {
      currentIndex.value = 0
    }
  }

  generatedVideos.value = selected

  let result = ''
  const domain = form.value.domain.replace(/^https?:\/\//, '').replace(/\/$/, '')
  const codes = []

  selected.forEach(vid => {
    // Ambil 5 karakter terakhir dari slug (Unik ID)
    const shortId = vid.slug.slice(-5)

    // Susun URL hanya menggunakan ID unik ditambah akhiran .mp4
    const url = `https://${domain}${form.value.pathFormat}${shortId}.mp4`

    // Kumpulkan kode akses
    codes.push({
      title: vid.title,
      code: vid.code || null,
      url: url
    })

    // Susun Format Teks
    if (form.value.postModel === 'model1') {
      result += `${url}\n`
    } else if (form.value.postModel === 'model2') {
      result += `${vid.title}\n${url}\n\n`
    } else if (form.value.postModel === 'model3') {
      result += `<p>${vid.title}<br><a href="${url}">${url}</a></p>\n`
    }
  })

  // Append Telegram Link at the bottom based on the model format
  const telegramUrl = 'https://t.me/asupanindobokep';
  const telegramTitle = 'Join Grup Telegram';
  
  if (form.value.postModel === 'model1') {
    result += `\n${telegramUrl}`
  } else if (form.value.postModel === 'model2') {
    result += `${telegramTitle}\n${telegramUrl}\n\n`
  } else if (form.value.postModel === 'model3') {
    result += `<p>${telegramTitle}<br><a href="${telegramUrl}">${telegramUrl}</a></p>\n`
  }

  generatedText.value = result.trim()
  generatedCodes.value = codes
  copiedIndex.value = -1
}

const copyToClipboard = () => {
  navigator.clipboard.writeText(generatedText.value)
    .then(() => {
      copyBtnText.value = 'Tercopy! ✅'
      setTimeout(() => {
        copyBtnText.value = 'Copy All'
      }, 2000)
    })
    .catch(err => console.error('Gagal copy: ', err))
}

// Copy semua kode akses sekaligus
const copyAllCodes = () => {
  const allCodes = generatedCodes.value
    .filter(c => c.code)
    .map(c => `${c.title}\nKode: ${c.code}\n${c.url}`)
    .join('\n\n')
  
  navigator.clipboard.writeText(allCodes)
    .then(() => {
      copyCodeBtnText.value = 'Tercopy! ✅'
      setTimeout(() => {
        copyCodeBtnText.value = 'Copy All'
      }, 2000)
    })
    .catch(err => console.error('Gagal copy kode: ', err))
}

// Copy kode satuan
const copySingleCode = (code, index) => {
  navigator.clipboard.writeText(code)
    .then(() => {
      copiedIndex.value = index
      setTimeout(() => {
        copiedIndex.value = -1
      }, 1500)
    })
    .catch(err => console.error('Gagal copy: ', err))
}

const downloadThumbnail = async (vid) => {
  const url = vid.storage_type === 'r2' 
    ? `https://pub-1880d72cd0f343999d3197d949ff8213.r2.dev/${vid.slug}/thumbnail.jpg` 
    : `https://vz-80a83061-403.b-cdn.net/${vid.bunny_id}/thumbnail.jpg`
  try {
    const response = await fetch(url)
    if (!response.ok) throw new Error('Network error')
    const blob = await response.blob()
    const blobUrl = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = blobUrl
    a.download = `${vid.slug}.jpg`
    document.body.appendChild(a)
    a.click()
    document.body.removeChild(a)
    URL.revokeObjectURL(blobUrl)
  } catch (e) {
    // Fallback jika terblokir CORS
    const a = document.createElement('a')
    a.href = url
    a.target = '_blank'
    a.download = `${vid.slug}.jpg`
    document.body.appendChild(a)
    a.click()
    document.body.removeChild(a)
  }
}

onMounted(() => {
  fetchVideos()
})
</script>
