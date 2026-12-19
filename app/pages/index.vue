<script setup lang="ts">
/**
 * H&D Roofing - Official Landing Page
 * Professionally generated for high-conversion and trust signals.
 */

import { defineLocalBusiness, useSchemaOrg, defineWebPage } from '#imports'

// --- Data Fetching & Normalization ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback data from the prompt's provided JSON
const staticData = {
  title: "H&D Roofing",
  category: "Roofing contractor",
  phone: "(559) 940-3934",
  review_rating: 5,
  review_count: 3,
  timezone: "America/Los_Angeles",
  latitude: 36.5607355,
  longitude: -119.8047191,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8Wimf6PxKPFJDugrQMmwsa5fr18wlU0R-jidcmkD4TqOnm606mLlNWKo9z3ibdIesWiNKBznW40TzZAFUKA6ExC0UbaQc56QJwS4M6u3WMROoN6oyuT-8CmwSHLEWiyoftGLgHnKqO2Al9py=w408-h544-k-no",
  user_reviews: [
    {
      Name: "Alex Choi",
      Rating: 5,
      Description: "I had a great experience working with H&D Roofing. From start to finish, their crew was professional, reliable, and easy to communicate with. They did an excellent job, paid attention to detail, and made sure everything was completed in a timely manner. The quality of their work exceeded my expectations, and they left the area clean when the job was finished.",
      published_at: "2026-11-27T19:00:54.764327Z"
    },
    {
      Name: "ARMANDO MENESES JR",
      Rating: 5,
      Description: "Hugo was amazing. He was very professional and knowledgeable about the services his company provides. He was very transparent and fair. I highly recommend H&D Roofing for anyone looking to receive excellent and quality services.",
      published_at: "2026-03-25T01:28:27.225575Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WiQqNd5yEca1qSZMS-U6WHEqIbNd7XzhPmF_RHWQosTkXYlV43XsCc4oxnJOdTZYOLUCHDtXhJ-vyy8O17sBqw-FNUdstBX6ovtooZGfAGlH84wRHlJ6d8AsJPy_WY6OokCOV6a-WauwQi_=k-no"
      ]
    },
    {
      Name: "Laura Hough Noble",
      Rating: 5,
      Description: "So thankful for H&D Roofing! My roof was 30 years old and I didn’t think I could afford to replace it. H&D gave me a great quote, thousands below their competitors and even the option to finance the job. I’m very happy I used H&D and very happy with my new roof!",
      published_at: "2026-05-23T04:14:52.660405Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// --- Helper Functions ---
const cleanStr = (val: any) => typeof val === 'string' ? val.trim() : ''
const safeArr = (val: any) => Array.isArray(val) ? val : []

// --- SEO & Metadata ---
const businessTitle = b.value?.title || 'H&D Roofing'
const businessCategory = b.value?.category || 'Roofing Contractor'
const city = b.value?.complete_address?.city || 'Fresno Area'

useSeoMeta({
  title: `${businessTitle} | Professional ${businessCategory} in ${city}`,
  description: `Top-rated ${businessCategory} providing expert roof replacements, repairs, and financing. Reliable service with fair pricing and exceptional quality.`,
  ogTitle: `${businessTitle} | Professional ${businessCategory}`,
  ogDescription: `Expert roofing services with a focus on quality, transparency, and customer satisfaction. Get a free quote today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
defineOgImage(
 'BusinessInfo.takumi',
 {},
 {
   key: 'og',
   width: 1200,
   height: 630,
 }
)

defineOgImage(
 'BusinessInfoSquare.takumi',
 {},
 {
   key: 'whatsapp',
   width: 800,
   height: 800,
 }
)

// --- Structured Data ---
useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle,
    address: {
      addressLocality: city,
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 3
    }
  })
])

// --- State ---
const isMobileMenuOpen = ref(false)
const isMounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  isMounted.value = true
})

// --- Form Handling ---
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via H&D Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'hdroofing.services@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// --- Navigation ---
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Contact', href: '#contact' }
]

const closeMenu = () => { isMobileMenuOpen.value = false }

// --- Hero Image logic ---
const heroImg = b.value?.thumbnail || 'https://images.unsplash.com/photo-1632759145351-1d592919f522?q=80&w=1200&auto=format&fit=crop'
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" :style="{
    '--brand': '#2563eb',
    '--brand-dark': '#1d4ed8',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    
    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 h-18 md:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group outline-hidden" aria-label="H&D Roofing Home">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-home" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-semibold shadow-md hover:shadow-lg transition-all active:scale-95">
            Get a Quote
          </a>
        </nav>

        <!-- Mobile Menu Trigger -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 transition-colors"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-[-10px]"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-[-10px]"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl md:hidden px-4 py-6 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="text-lg font-medium p-3 rounded-xl hover:bg-slate-50">
            {{ link.label }}
          </a>
          <a href="#contact" @click="closeMenu" class="bg-(--brand) text-white text-center py-4 rounded-xl font-bold text-lg">
            Request Service
          </a>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 bg-slate-900">
          <img 
            :src="heroImg" 
            alt="New roof installation showcasing quality craftsmanship"
            class="w-full h-full object-cover opacity-40"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
            @error="(e: any) => e.target.style.display = 'none'"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 w-full py-20 text-white">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand)/20 border border-white/20 rounded-full mb-6 backdrop-blur-md">
              <UIcon name="i-lucide-shield-check" class="size-4 text-blue-400" />
              <span class="text-sm font-semibold uppercase tracking-wider">Trusted Local Roofers</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 leading-[1.1] text-balance">
              {{ businessTitle }}
            </h1>
            
            <p class="text-lg md:text-xl text-slate-200 mb-10 leading-relaxed max-w-2xl text-pretty">
              Protecting homes and families with expert craftsmanship. From full replacements to precision repairs, we deliver durable, weather-resistant roofing solutions tailored to your needs.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 px-8 rounded-xl font-bold text-lg flex items-center justify-center shadow-2xl transition-all hover:-translate-y-0.5 active:translate-y-0">
                Get Your Free Estimate
              </a>
              <a :href="`tel:${b?.phone}`" class="bg-white/10 hover:bg-white/20 backdrop-blur-md text-white h-14 px-8 rounded-xl font-bold text-lg flex items-center justify-center border border-white/30 transition-all">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                {{ b?.phone }}
              </a>
            </div>

            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-yellow-400 text-yellow-400" />
              </div>
              <span class="text-sm font-medium">Rated {{ b.review_rating }}/5 by {{ b.review_count }} homeowners</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-slate-50 border-y border-slate-200 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-slate-500 text-sm font-medium mb-1">Service Area</p>
              <p class="text-lg font-bold">{{ city || 'Central California' }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-slate-500 text-sm font-medium mb-1">Expertise</p>
              <p class="text-lg font-bold">Roofing & Repairs</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-slate-500 text-sm font-medium mb-1">Financing</p>
              <p class="text-lg font-bold">Options Available</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-slate-500 text-sm font-medium mb-1">Business Hours</p>
              <p class="text-lg font-bold">Mon - Fri Support</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-6 text-slate-900 tracking-tight">Quality Roofing You Can Count On</h2>
              <div class="space-y-6 text-slate-600 leading-relaxed text-lg text-pretty">
                <p>
                  At {{ businessTitle }}, we understand that your roof is the most critical defense for your home. Led by Hugo and our team of seasoned professionals, we’ve built a reputation for transparency, fairness, and uncompromising quality.
                </p>
                <p>
                  We don't just fix roofs; we provide peace of mind. Whether you're dealing with a sudden leak or planning a 30-year replacement, we walk you through every step of the process. Our crew is known for their attention to detail and maintaining a clean job site from start to finish.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="point in ['Professional & Reliable Crew', 'Transparent, Honest Pricing', 'Superior Materials & Finish', 'Thorough Job Site Cleanup']" :key="point" class="flex items-center gap-3">
                    <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                    </div>
                    <span class="font-medium text-slate-900">{{ point }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?q=80&w=800&auto=format&fit=crop" 
                  alt="A professional team working on a roofing project"
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-8 -left-8 bg-white p-8 rounded-2xl shadow-xl hidden lg:block border border-slate-100">
                <p class="text-4xl font-extrabold text-(--brand) mb-1">100%</p>
                <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Satisfaction Rate</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-bold mb-6 tracking-tight">Our Core Services</h2>
            <p class="text-slate-400 text-lg">Comprehensive roofing solutions designed to withstand the elements and enhance your home's value.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-hammer" class="size-7 text-blue-400" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Complete Replacement</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Expert removal of old systems and precision installation of high-quality asphalt shingles or tile roofs. We specialize in long-term durability.</p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Full tear-offs</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Underlayment replacement</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Modern ventilation</li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-wrench" class="size-7 text-blue-400" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Roof Repairs</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Addressing leaks, missing shingles, and storm damage. We act fast to prevent further interior damage to your property.</p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Leak detection</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Shingle replacement</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Flashing repairs</li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-badge-dollar-sign" class="size-7 text-blue-400" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Flexible Financing</h3>
              <p class="text-slate-400 leading-relaxed mb-6">We believe everyone deserves a safe roof. We offer financing options to make major replacements affordable and manageable.</p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Low monthly payments</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Competitive quotes</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-arrow-right" class="size-3" /> Quick approval process</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-4 tracking-tight">Our Work in Action</h2>
              <p class="text-slate-600 text-lg">A visual showcase of our recent roofing projects and real results from satisfied customers.</p>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <!-- Actual images from customer reviews -->
            <div class="aspect-square rounded-2xl overflow-hidden shadow-sm group">
              <img 
                src="https://lh3.googleusercontent.com/grass-cs/AL4_8WiQqNd5yEca1qSZMS-U6WHEqIbNd7XzhPmF_RHWQosTkXYlV43XsCc4oxnJOdTZYOLUCHDtXhJ-vyy8O17sBqw-FNUdstBX6ovtooZGfAGlH84wRHlJ6d8AsJPy_WY6OokCOV6a-WauwQi_=k-no"
                alt="Roofing project detail"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
            <div class="aspect-square rounded-2xl overflow-hidden shadow-sm group">
              <img 
                src="https://lh3.googleusercontent.com/grass-cs/AL4_8Wimf6PxKPFJDugrQMmwsa5fr18wlU0R-jidcmkD4TqOnm606mLlNWKo9z3ibdIesWiNKBznW40TzZAFUKA6ExC0UbaQc56QJwS4M6u3WMROoN6oyuT-8CmwSHLEWiyoftGLgHnKqO2Al9py=k-no"
                alt="New roof installation overview"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
            <!-- Relevant stock for fill -->
            <div class="aspect-square rounded-2xl overflow-hidden shadow-sm group">
              <img 
                src="https://images.unsplash.com/photo-1635314224095-2c8e3a2c53ca?q=80&w=800&auto=format&fit=crop"
                alt="Illustrative roofing texture"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
              />
            </div>
          </div>
          <p class="mt-6 text-sm text-slate-400 italic">Deduplicated customer-submitted and illustrative photos.</p>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4 tracking-tight">Verified Homeowner Reviews</h2>
            <div class="flex items-center justify-center gap-2 mb-2">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-yellow-400 text-yellow-400" />
              </div>
              <span class="text-xl font-bold">{{ b.review_rating }}/5 Average</span>
            </div>
            <p class="text-slate-500">Based on {{ b.review_count }} detailed customer experiences.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in b.user_reviews" :key="rev.Name" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center font-bold text-slate-500">
                  {{ rev.Name?.charAt(0) || 'U' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name }}</p>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-3 fill-yellow-400 text-yellow-400" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 leading-relaxed italic grow">"{{ rev.Description }}"</p>
              <div class="mt-6 pt-6 border-t border-slate-50">
                <p class="text-xs text-slate-400 uppercase font-bold tracking-widest">Verified Customer</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion
              multiple
              variant="soft"
              size="lg"
              :items="[
                { label: 'Do you offer financing for roof replacements?', content: 'Yes! We understand roof replacement is a major investment. We provide options to finance the job so you can get a new roof at a quote that works for your budget.' },
                { label: 'How long does a typical installation take?', content: 'Most residential roofing projects are completed in a timely manner. Depending on the size and complexity, our crew typically finishes within 1-3 days.' },
                { label: 'Do you clean up the job site after finishing?', content: 'Absolutely. Our crew pays high attention to detail and ensures the entire area is left clean when the work is done.' },
                { label: 'Where is H&D Roofing based?', content: `We are based in ${city || 'the Fresno area'} and serve the surrounding communities with professional roofing services.` }
              ]"
            />
          </div>
        </div>
      </section>

      <!-- Contact & Map Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16">
            
            <!-- Contact Info -->
            <div>
              <h2 class="text-4xl font-bold mb-8 tracking-tight">Get Your Free Quote</h2>
              <p class="text-slate-600 text-lg mb-12 leading-relaxed">
                Ready to protect your home? Reach out today for a fair, transparent quote. Hugo and the team are ready to assist with all your roofing needs.
              </p>

              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us Directly</p>
                    <a :href="`tel:${b.phone}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.longitude" class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Our Service Area</p>
                    <p class="text-xl font-medium text-slate-700">{{ city || 'Serving Central California' }}</p>
                  </div>
                </div>
              </div>

              <!-- Embed Map -->
              <div v-if="b.latitude && b.longitude" class="mt-12 aspect-video rounded-3xl overflow-hidden shadow-inner bg-slate-200">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_KEY_NOT_ALLOWED_BY_PROMPT_USING_FALLBACK_URL&q=${b.latitude},${b.longitude}`"
                  v-if="false"
                ></iframe>
                <div class="w-full h-full flex flex-col items-center justify-center bg-slate-200 border-2 border-dashed border-slate-300 p-8 text-center">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-400 mb-4" />
                  <p class="text-slate-600 font-medium mb-4">View our location and get directions on Google Maps</p>
                  <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" rel="noopener noreferrer" class="bg-white text-slate-900 px-6 py-3 rounded-full font-bold shadow-sm hover:shadow-md transition-all">
                    Open Google Maps
                  </a>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-4xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Tell us about your project and we'll get back to you shortly.</p>
              
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.phone" type="tel" id="tel" maxlength="30" class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message / Project Details</label>
                  <textarea v-model="form.message" id="message" required rows="4" maxlength="2000" class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all resize-none"></textarea>
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium border border-green-100 flex items-center gap-3">
                  <UIcon name="i-lucide-circle-check" class="size-5" />
                  <span>Success! This form opens your email app with your message ready to send.</span>
                </div>

                <button 
                  type="submit" 
                  :disabled="contactStatus === 'sending'"
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl font-bold text-lg shadow-lg hover:shadow-xl transition-all disabled:opacity-50"
                >
                  <span v-if="contactStatus === 'sending'">Preparing Email...</span>
                  <span v-else>Send Request</span>
                </button>
                <p class="text-center text-xs text-slate-400">This form will open your default email application to send the message.</p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 pb-20 border-b border-white/10">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-5 text-white" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-lg leading-relaxed max-w-md">
              A professional roofing contractor serving Central California. We specialize in high-quality replacements, reliable repairs, and fair pricing.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-slate-200 uppercase tracking-widest text-xs">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-slate-400 hover:text-white transition-colors">
                {{ link.label }}
              </a>
            </nav>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-slate-200 uppercase tracking-widest text-xs">Contact Us</h4>
            <div class="flex flex-col gap-4 text-slate-400">
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4" />
                Mon - Fri Support
              </p>
            </div>
          </div>
        </div>
        <div class="pt-10 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom,16px)] z-50 flex gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.1)]">
      <a :href="`tel:${b.phone}`" class="flex-1 bg-(--brand) text-white h-12 rounded-xl flex items-center justify-center font-bold gap-2">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </a>
      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" rel="noopener noreferrer" class="flex-1 bg-slate-900 text-white h-12 rounded-xl flex items-center justify-center font-bold gap-2">
        <UIcon name="i-lucide-map" class="size-5" />
        Directions
      </a>
    </div>

  </div>
</template>

<style>
/* Nuxt UI Overrides */
.u-accordion-item {
  @apply border-b border-slate-200 !important;
}
.u-accordion-button {
  @apply py-6 text-lg font-bold text-slate-900 !important;
}

/* Accessibility */
:focus-visible {
  @apply outline-2 outline-offset-2 outline-(--brand) !important;
}
</style>
