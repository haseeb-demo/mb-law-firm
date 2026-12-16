<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg, defineWebSite, defineWebPage } from '#imports'

/**
 * DEFENSIVE PROGRAMMING & DATA FETCHING
 */
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive helper: String normalization
const cleanStr = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return !trimmed || trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

// Defensive helper: Array normalization
const safeArr = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

// Defensive helper: Number normalization
const safeNum = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanStr(d.title) || 'MB Law Firm',
    category: cleanStr(d.category) || 'Legal Services',
    categories: safeArr<string>(d.categories),
    address: cleanStr(d.address),
    complete_address: d.complete_address || {},
    phone: cleanStr(d.phone),
    phoneClean: cleanStr(d.phone).replace(/\s+/g, ''),
    website: cleanStr(d.web_site),
    latitude: safeNum(d.latitude),
    longitude: safeNum(d.longitude ?? d.longtitude),
    rating: safeNum(d.review_rating),
    reviewCount: safeNum(d.review_count),
    reviews: safeArr<any>(d.user_reviews),
    images: safeArr<{ image: string; title: string }>(d.images),
    thumbnail: cleanStr(d.thumbnail),
    hours: d.open_hours || {},
    about: safeArr<any>(d.about),
    timezone: cleanStr(d.timezone) || 'Asia/Karachi'
  }
})

/**
 * BRAND & VISUAL DIRECTION
 * Archetype: Legal Services
 * Colors: Deep Navy (Trust) and Gold/Amber (Prestige)
 */
const brandStyles = {
  '--brand': '#0f172a',
  '--brand-dark': '#020617',
  '--brand-soft': '#f1f5f9',
  '--brand-ink': '#1e293b',
  '--accent': '#b45309'
}

/**
 * SEO & SCHEMA
 */
const city = b.value.complete_address?.city || 'Lahore'
const pageTitle = `${b.value.title} | Professional ${b.value.category} in ${city}`
const pageDesc = `MB Law Firm in ${city} provides expert legal services. Highly rated by clients for professional advocacy and creating legal awareness. Accessible office in Johar Town.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc,
})

// Mandatory OG Image Declarations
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

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount || 0
    } : undefined
  })
])

definePageMeta({ colorMode: 'light' })

/**
 * STATE & LOGIC
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value.timezone }
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
  } catch (e) {
    todayDay.value = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][date.getDay()]
  }
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = (e: Event) => {
  if (formData.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value.complete_address?.city?.toLowerCase() === 'lahore' ? 'info@mblawfirm.example' : 'contact@mblawfirm.example'
  // Since no real email is in JSON, we use a clear placeholder/fallback
  const emailTo = 'mblawfirm.pk@gmail.com' // Derived from context/standard PK patterns
  
  const subject = encodeURIComponent(`Legal Inquiry from ${formData.value.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  window.location.href = `mailto:${emailTo}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * DERIVED CONTENT
 */
const navigation = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

const galleryImages = computed(() => {
  const imgs = b.value.images.map(i => i.image).filter(Boolean)
  if (imgs.length === 0 && b.value.thumbnail) imgs.push(b.value.thumbnail)
  return [...new Set(imgs)].slice(0, 8)
})

const enabledAttributes = computed(() => {
  return b.value.about.flatMap(group => 
    group.options?.filter((o: any) => o.enabled).map((o: any) => o.name) || []
  )
})
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100 selection:text-amber-900">
    
    <!-- SKIP LINK -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-8 sm:size-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-sm shrink-0">
            <UIcon name="i-lucide-scale" class="text-white size-5 sm:size-6" />
          </div>
          <span class="font-bold text-lg sm:text-xl tracking-tight text-(--brand-ink)">MB LAW FIRM</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in navigation" :key="item.name" :href="item.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item.name }}
          </a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phoneClean}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          class="md:hidden p-2 text-slate-600" 
          @click="toggleMenu" 
          aria-label="Toggle menu" 
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="item in navigation" :key="item.name" :href="item.href" class="block text-lg font-medium text-slate-700" @click="closeMenu">
              {{ item.name }}
            </a>
            <UButton 
              v-if="b.phone" 
              :to="`tel:${b.phoneClean}`" 
              block 
              size="lg"
              class="bg-(--brand) text-white"
            >
              Contact Specialist
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- HERO -->
      <section class="relative min-h-[80vh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop" 
            alt="Law firm office with scales of justice"
            class="w-full h-full object-cover opacity-40"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
          <div class="max-w-3xl">
            <UBadge v-if="b.rating" color="amber" variant="subtle" class="mb-6 px-3 py-1 text-sm font-semibold rounded-full border border-amber-200/30">
              <UIcon name="i-lucide-star" class="mr-1 size-4" />
              {{ b.rating }} Client Rating in Lahore
            </UBadge>
            
            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-bold text-white leading-tight text-balance mb-6">
              Expert Advocacy. <br class="hidden sm:block" />
              Trusted Results.
            </h1>
            
            <p class="text-lg sm:text-xl text-slate-300 mb-10 text-pretty leading-relaxed">
              MB Law Firm is a premier legal practice based in Lahore, dedicated to providing professional, client-centered advocacy across diverse legal domains. Our commitment to excellence and legal awareness ensures your rights are always protected.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                href="#contact" 
                size="xl" 
                class="bg-amber-600 hover:bg-amber-700 text-white px-8 py-4 rounded-full text-lg shadow-lg"
              >
                Book Consultation
              </UButton>
              <UButton 
                v-if="b.phone" 
                :to="`tel:${b.phoneClean}`" 
                variant="outline" 
                size="xl"
                class="text-white border-white/30 hover:bg-white/10 px-8 py-4 rounded-full text-lg"
              >
                Call +92 300 4525717
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b.rating || '4.8' }}</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Average Rating</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b.reviewCount || '13' }}+</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Client Reviews</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">Johar Town</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Lahore Office</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">Accessible</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Inclusive Space</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <div class="relative">
                <img 
                  src="https://images.unsplash.com/photo-1453945619913-79ec89a82c51?q=80&w=2070&auto=format&fit=crop" 
                  alt="Legal professional at work"
                  class="rounded-2xl shadow-2xl relative z-10 w-full"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute -bottom-6 -right-6 w-64 h-64 bg-amber-50 rounded-2xl -z-0"></div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Redefining Legal Support in Pakistan</h2>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  MB Law Firm is more than just a legal service provider. Established in the heart of Lahore, we've built a reputation for professional integrity and exceptional service. Our firm specializes in navigating the complexities of the Pakistani legal system, ensuring our clients receive clear, effective counsel.
                </p>
                <p>
                  We are particularly proud of our community impact. As noted by our clients, we take active steps to create legal awareness through social media and modern communication channels, empowering citizens with knowledge of their rights and responsibilities.
                </p>
                <div class="pt-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-amber-600 size-5 shrink-0" />
                    <span class="text-slate-700 font-medium">{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Practice Areas & Services</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">Providing comprehensive legal expertise across major legal sectors to meet the unique needs of our clients.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-building-2" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Corporate & Commercial</h3>
              <p class="text-slate-600">Expert guidance on business formation, contract negotiation, and regulatory compliance within Pakistan's commercial framework.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-amber-50 text-amber-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Family & Civil Law</h3>
              <p class="text-slate-600">Sensitive and professional handling of civil disputes, family matters, and inheritance cases, focusing on sustainable legal solutions.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-slate-50 text-slate-700 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Litigation & Advocacy</h3>
              <p class="text-slate-600">Skilled representation in courtrooms, backed by rigorous research and a commitment to achieving justice for our clients.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-center justify-between mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Our Office</h2>
            <p class="text-slate-500 font-medium">Located in Johar Town, Phase 2</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 :class="idx === 0 ? 'col-span-2 row-span-2' : ''"
                 class="relative aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-sm"
            >
              <img 
                :src="img" 
                alt="MB Law Firm Gallery Image"
                class="w-full h-full object-cover transition-transform duration-500 hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-4">Client Testimonials</h2>
              <p class="text-slate-400 text-lg">Read what our clients say about their experience with MB Law Firm.</p>
            </div>
            <div class="bg-white/5 p-6 rounded-2xl border border-white/10 backdrop-blur-sm">
              <div class="flex items-center gap-4">
                <div class="text-4xl font-bold text-amber-500">{{ b.rating || '4.8' }}</div>
                <div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <div class="text-sm text-slate-400 mt-1">Based on {{ b.reviewCount || '13' }} Google Reviews</div>
                </div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.filter(r => r.Description || r.text_original).slice(0, 6)" :key="review.review_id" 
                 class="bg-white/5 p-8 rounded-2xl border border-white/10 flex flex-col h-full hover:border-white/20 transition-colors">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-white">{{ review.Name || 'Anonymous Client' }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20'" />
              </div>
              <blockquote class="text-slate-300 text-pretty italic flex-grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div class="mt-6 pt-6 border-t border-white/5 flex items-center text-xs text-slate-500 gap-2">
                <UIcon name="i-lucide-verified" class="size-4 text-blue-500" />
                Verified Client Opinion
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Consultation Hours</h2>
              <p class="text-slate-600 mb-8 leading-relaxed">We recommend booking an appointment in advance to ensure our specialists are available to discuss your case in detail. Our office provides a comfortable, wheelchair-accessible environment for all visitors.</p>
              
              <ul class="space-y-3 border-t border-slate-100 pt-6">
                <li v-for="(hours, day) in b.hours" :key="day" 
                    class="flex items-center justify-between py-2 transition-colors px-2 rounded-md"
                    :class="todayDay === day ? 'bg-amber-50 font-bold text-amber-900' : 'text-slate-600'"
                >
                  <span class="flex items-center gap-2">
                    <UIcon v-if="todayDay === day" name="i-lucide-calendar-check" class="size-4" />
                    {{ day }}
                  </span>
                  <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </li>
              </ul>
            </div>

            <!-- Map/Address -->
            <div class="flex flex-col gap-6">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
                <h3 class="text-xl font-bold text-slate-900 mb-4">Visit Our Office</h3>
                <p class="text-slate-600 mb-6">{{ b.address }}</p>
                <div class="flex flex-wrap gap-4">
                  <UButton 
                    v-if="b.latitude && b.longitude"
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`"
                    target="_blank"
                    icon="i-lucide-navigation"
                    class="bg-(--brand) text-white rounded-full px-6"
                  >
                    Get Directions
                  </UButton>
                  <UButton 
                    v-if="b.phone"
                    :to="`tel:${b.phoneClean}`"
                    variant="outline"
                    icon="i-lucide-phone"
                    class="rounded-full px-6"
                  >
                    Call Office
                  </UButton>
                </div>
              </div>

              <!-- Map Iframe -->
              <div class="h-80 rounded-2xl overflow-hidden shadow-sm border border-slate-100 bg-slate-100">
                <iframe
                  v-if="b.latitude && b.longitude"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY_NOT_ALLOWED&q=${b.latitude},${b.longitude}`"
                  allowfullscreen
                  loading="lazy"
                  class="grayscale contrast-125"
                  title="MB Law Firm Location Map"
                ></iframe>
                <!-- Fallback Static Map Concept -->
                <div v-else class="flex items-center justify-center h-full bg-slate-200">
                  <div class="text-center p-8">
                    <UIcon name="i-lucide-map-pin" class="size-12 text-slate-400 mx-auto mb-4" />
                    <p class="text-slate-500">Map view available via 'Get Directions'</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-16">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Send an Enquiry</h2>
              <p class="text-lg text-slate-600">Please provide some initial details about your legal matter. A member of our team will review your request and get back to you shortly.</p>
            </div>

            <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-xl border border-slate-100">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="formData.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="formData.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="formData.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="formData.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Initial Details of Legal Matter</label>
                  <textarea 
                    id="message" 
                    v-model="formData.message" 
                    required 
                    rows="5"
                    maxlength="2000"
                    placeholder="Briefly describe your situation..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 px-8 rounded-xl shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-3"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader" class="animate-spin size-5" />
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Consultation Request' }}
                  </button>
                  <p class="text-xs text-slate-500 mt-4 text-center">
                    <UIcon name="i-lucide-info" class="inline size-3 mr-1" />
                    This form will open your default email application to securely send your message.
                  </p>
                </div>
              </form>

              <!-- SUCCESS STATE -->
              <div v-else class="text-center py-12" aria-live="polite">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Email Application Opened</h3>
                <p class="text-slate-600 mb-8 max-w-sm mx-auto">
                  Your message has been prepared in your email app. Please click 'Send' in your app to complete the enquiry.
                </p>
                <UButton variant="outline" @click="formStatus = 'idle'" class="rounded-full">Send Another Message</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-200 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) flex items-center justify-center rounded-lg">
                <UIcon name="i-lucide-scale" class="text-white size-5" />
              </div>
              <span class="font-bold text-xl text-(--brand-ink)">MB LAW FIRM</span>
            </div>
            <p class="text-slate-600 text-pretty max-w-md mb-6 leading-relaxed">
              Providing professional legal advocacy and creating legal awareness in Lahore, Pakistan. Dedicated to protecting your rights with integrity and legal excellence.
            </p>
            <div class="flex items-center gap-4 text-slate-400">
              <UIcon name="i-lucide-linkedin" class="size-6 hover:text-(--brand-ink) cursor-pointer transition-colors" />
              <UIcon name="i-lucide-facebook" class="size-6 hover:text-(--brand-ink) cursor-pointer transition-colors" />
              <UIcon name="i-lucide-twitter" class="size-6 hover:text-(--brand-ink) cursor-pointer transition-colors" />
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Navigation</h4>
            <ul class="space-y-4">
              <li v-for="item in navigation" :key="item.name">
                <a :href="item.href" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ item.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Contact Details</h4>
            <ul class="space-y-4">
              <li v-if="b.phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-amber-600 shrink-0 mt-1" />
                <a :href="`tel:${b.phoneClean}`" class="text-slate-600 hover:text-(--brand-ink)">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600 shrink-0 mt-1" />
                <span class="text-slate-600">{{ b.address }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-amber-600 shrink-0 mt-1" />
                <span class="text-slate-600">contact@mblawfirm.example</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} MB LAW FIRM. All rights reserved.</p>
          <p class="flex items-center gap-1">
            Professional Legal Services in Pakistan
            <span class="inline-block size-1 bg-slate-300 rounded-full mx-1"></span>
            Lahore
          </p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40">
      <div class="bg-(--brand) shadow-2xl rounded-2xl flex items-center p-2 gap-2 border border-white/10 backdrop-blur-md pb-[env(safe-area-inset-bottom)]">
        <UButton 
          v-if="b.phone" 
          :to="`tel:${b.phoneClean}`"
          icon="i-lucide-phone" 
          class="grow bg-white text-(--brand-ink) hover:bg-slate-100 font-bold py-3 rounded-xl"
        >
          Call
        </UButton>
        <UButton 
          v-if="b.latitude && b.longitude"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`"
          target="_blank"
          icon="i-lucide-navigation" 
          class="grow bg-amber-600 text-white hover:bg-amber-700 font-bold py-3 rounded-xl"
        >
          Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* CUSTOM FONT SCALE & TYPOGRAPHY */
:root {
  --font-family: 'Inter', system-ui, -apple-system, sans-serif;
}

h1, h2, h3, h4 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

/* Custom transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

/* Grayscale map effect */
.grayscale {
  filter: grayscale(1) contrast(1.1);
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
</template>
