
<script setup lang="ts">
import { ref, computed, reactive, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded business dataset fallback
const fallbackData = {
  longitude: 67.1754108,
  latitude: 24.8330502,
  longtitude: 67.1754108,
  input_id: "331d3257-6e61-4b50-aefb-36e2e58345e7",
  link: "https://www.google.com/maps/place/H.A+Dental+Care+%26+medical+clinic/data=!4m7!3m6!1s0x3eb33b00328541d1:0x4856658f07fb9f15!8m2!3d24.8330502!4d67.1754108!16s%2Fg%2F11_00q0rv7!19sChIJ0UGFMgA7sz4RFZ_7B49lVkg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "5212465283716587285",
  title: "H.A Dental Care & medical clinic",
  categories: ["Dentist"],
  category: "Dentist",
  address: "R5MG+65M H.A Dental Care & medical clinic, Sector 36 D Landhi Town, Karachi, Pakistan",
  open_hours: {
    Friday: ["11 AM–10:30 PM"],
    Monday: ["11 AM–10:30 PM"],
    Saturday: ["11 AM–10:30 PM"],
    Sunday: ["11 AM–10:30 PM"],
    Thursday: ["11 AM–10:30 PM"],
    Tuesday: ["11 AM–10:30 PM"],
    Wednesday: ["11 AM–10:30 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 312 2828929",
  plus_code: "",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33b00328541d1:0x4856658f07fb9f15",
  street_view_url: "",
  place_id: "ChIJ0UGFMgA7sz4RFZ_7B49lVkg",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  complete_address: {
    borough: "Sector 36 D Landhi Town",
    street: "R5MG+65M",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Syed Mubashir",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKDJGyuTh1arlpsyac6DU1rwP-M-UYz071CpY6d4wK0OJCLZg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "good experience Dr 👍",
      Images: null,
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tJMFYyRnRXRk5ZV1hrM04yc3lWbGg0WWtsbFltYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/106051165375179839767/reviews?hl=en-US",
      posted_at_unix_micros: 1794766548207058,
      updated_at_unix_micros: 1794766548207058,
      language: "en",
      translated_lang: "",
      text_original: "good experience Dr 👍",
      text_translated: "",
      published_at: "2026-11-15T18:15:48.207058Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live data with fallback
const { data: apiDataPrimary } = await useFetch('/api/info.json', { default: () => null })
const { data: apiDataSecondary } = await useFetch('api/info.json', { default: () => null })

const b = computed(() => {
  const live = apiDataPrimary.value || apiDataSecondary.value
  return (live && typeof live === 'object' && Object.keys(live).length > 0) ? live : fallbackData
})

// Clean computed properties
const title = computed(() => cleanString(b.value?.title) || 'H.A Dental Care & medical clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dentist')
const phone = computed(() => cleanString(b.value?.phone))
const phoneClean = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Sector 36 D Landhi Town')
const mapsLink = computed(() => cleanString(b.value?.link))

const lat = computed(() => safeNumber(b.value?.latitude ?? b.value?.lat))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude ?? b.value?.lng))

const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)

// Normalized Reviews
const selectedReviews = computed(() => {
  const rawList = [
    ...safeArray(b.value?.user_reviews),
    ...safeArray(b.value?.user_reviews_extended)
  ]
  const uniqueMap = new Map()
  for (const item of rawList) {
    if (!item || typeof item !== 'object') continue
    const id = item.review_id || item.Name || Math.random().toString()
    if (!uniqueMap.has(id)) {
      const desc = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
      if (desc) {
        uniqueMap.set(id, {
          id,
          name: cleanString(item.Name) || 'Patient',
          profilePic: cleanString(item.ProfilePicture),
          rating: safeNumber(item.Rating ?? item.rating_float) || 5,
          text: desc,
          when: cleanString(item.When) || 'Recently',
          authorUrl: cleanString(item.author_url)
        })
      }
    }
  }
  return Array.from(uniqueMap.values()).slice(0, 6)
})

// Normalized Hours
const hoursList = computed(() => {
  const raw = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => {
    const timeArr = safeArray(raw[day])
    const formattedTimes = timeArr.map(t => cleanString(t)).filter(Boolean)
    return {
      day,
      hours: formattedTimes.length > 0 ? formattedTimes.join(', ') : 'Closed'
    }
  })
})

// Current Day highlighting
const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const now = new Date()
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const dayStr = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(now)
    currentDayName.value = dayStr
  } catch {
    currentDayName.value = ''
  }
})

// Responsive Mobile Menu
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form State
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  formErrorMessage.value = ''

  // Silent honeypot trap
  if (formState.website) {
    formStatus.value = 'success'
    return
  }

  const nameVal = cleanString(formState.name)
  const emailVal = cleanString(formState.email)
  const phoneVal = cleanString(formState.phone)
  const messageVal = cleanString(formState.message)

  if (!nameVal || nameVal.length > 100) {
    formErrorMessage.value = 'Please provide your name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal || !emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (!messageVal || messageVal.length > 2000) {
    formErrorMessage.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = 'info@hadentalcare.com'
  const subject = encodeURIComponent(`Enquiry from ${nameVal} via Website`)
  const body = encodeURIComponent(
    `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${messageVal}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// SEO Meta Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const pageTitle = `${title.value} | ${category.value} in ${borough.value}, ${city.value}`
const pageDescription = `Professional dental care and medical clinic services at ${title.value} in ${borough.value}, ${city.value}. High-quality patient consultations and consultations.`

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  {
    '@type': 'Dentist',
    name: title.value,
    description: pageDescription,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: address.value || undefined,
      addressLocality: city.value,
      addressRegion: 'Sindh',
      addressCountry: 'PK'
    },
    geo: (lat.value && lng.value) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  }
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    <!-- Skip to Content Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-teal-700 text-white px-4 py-2 rounded-md shadow-lg outline-hidden">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <a href="#" class="flex items-center gap-3 text-left focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl shadow-sm shrink-0">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <div>
            <span class="block text-lg font-bold text-slate-900 leading-tight tracking-tight">{{ title }}</span>
            <span class="block text-xs font-medium text-teal-700 uppercase tracking-wider">{{ category }} • {{ city }}</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700" aria-label="Main Navigation">
          <a href="#about" class="hover:text-teal-600 transition-colors py-2">About Us</a>
          <a href="#services" class="hover:text-teal-600 transition-colors py-2">Services</a>
          <a href="#reviews" class="hover:text-teal-600 transition-colors py-2">Reviews</a>
          <a href="#hours" class="hover:text-teal-600 transition-colors py-2">Hours</a>
          <a href="#location" class="hover:text-teal-600 transition-colors py-2">Location</a>
          <a href="#faq" class="hover:text-teal-600 transition-colors py-2">FAQ</a>
        </nav>

        <!-- Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-teal-600 text-white font-semibold text-sm shadow-sm hover:bg-teal-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Clinic</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 shadow-xl"
      >
        <nav class="flex flex-col gap-3 font-medium text-slate-800 text-base" aria-label="Mobile Navigation">
          <a href="#about" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">About Us</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors" @click="closeMobileMenu">Contact</a>
          <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="mt-2 w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-teal-600 text-white font-semibold text-center" @click="closeMobileMenu">
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-linear-to-b from-teal-50/70 via-white to-slate-50 py-16 sm:py-24 border-b border-slate-200/60 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl">
            <!-- Category & Rating Badges -->
            <div class="flex flex-wrap items-center gap-3 mb-6">
              <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wide">
                <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                {{ category }} & Medical Clinic
              </span>
              <div v-if="reviewRating" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-amber-50 border border-amber-200/80 text-amber-900 text-xs font-semibold">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span>{{ reviewRating.toFixed(1) }} Rating</span>
                <span class="text-amber-700/80">({{ reviewCount }} {{ reviewCount === 1 ? 'review' : 'reviews' }})</span>
              </div>
            </div>

            <!-- Main Heading -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
              {{ title }}
            </h1>

            <!-- Supporting Paragraph -->
            <p class="mt-6 text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty">
              Dedicated healthcare and general dental consultation services located in {{ borough }}, {{ city }}. Convenient appointments and patient-first care.
            </p>

            <!-- Call to Actions -->
            <div class="mt-8 flex flex-wrap items-center gap-4">
              <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-base shadow-md shadow-teal-600/20 transition-all hover:shadow-lg focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call {{ phone }}</span>
              </a>
              <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-bold text-base border border-slate-300 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400">
                <UIcon name="i-lucide-mail" class="size-5 text-teal-600" />
                <span>Send Message</span>
              </a>
              <a v-if="mapsLink" :href="mapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3.5 rounded-xl text-teal-700 hover:text-teal-800 font-semibold text-sm transition-colors">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Get Directions</span>
                <UIcon name="i-lucide-external-link" class="size-3.5" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="pt-4 md:pt-0">
              <span class="block text-xs font-semibold uppercase text-slate-500 tracking-wider">Service Category</span>
              <span class="block mt-1 text-base font-bold text-slate-900">{{ category }}</span>
            </div>
            <div class="pt-4 md:pt-0 md:pl-6">
              <span class="block text-xs font-semibold uppercase text-slate-500 tracking-wider">Location</span>
              <span class="block mt-1 text-base font-bold text-slate-900 truncate">{{ borough }}</span>
            </div>
            <div class="pt-4 md:pt-0 md:pl-6">
              <span class="block text-xs font-semibold uppercase text-slate-500 tracking-wider">Rating</span>
              <span class="block mt-1 text-base font-bold text-slate-900">{{ reviewRating }} / 5.0 Rating</span>
            </div>
            <div class="pt-4 md:pt-0 md:pl-6">
              <span class="block text-xs font-semibold uppercase text-slate-500 tracking-wider">Daily Hours</span>
              <span class="block mt-1 text-base font-bold text-teal-700">11:00 AM – 10:30 PM</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-20 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider mb-4">
                Healthcare Commitment
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                About {{ title }}
              </h2>
              <p class="mt-4 text-slate-600 text-lg leading-relaxed">
                Located in {{ borough }}, {{ city }}, {{ title }} provides comprehensive dental care alongside general medical consultation services. Our focus is delivering professional care, patient comfort, and reliable medical guidance in a clean and welcoming environment.
              </p>
              <p class="mt-3 text-slate-600 leading-relaxed">
                Whether you require general oral checkups, dental hygiene care, or basic medical consultations, our clinic provides convenient daily opening hours from 11:00 AM to 10:30 PM every day of the week.
              </p>

              <div class="mt-8 grid sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">7 Days a Week</h3>
                    <p class="text-xs text-slate-600 mt-0.5">Open Monday through Sunday for flexible patient visits.</p>
                  </div>
                </div>
                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Landhi Town Location</h3>
                    <p class="text-xs text-slate-600 mt-0.5">Conveniently situated in Sector 36 D, Karachi.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm relative">
                <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-teal-600" />
                  Key Information
                </h3>
                <dl class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Clinic Category</dt>
                    <dd class="font-semibold text-slate-900">{{ category }} & Medical</dd>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">City</dt>
                    <dd class="font-semibold text-slate-900">{{ city }}</dd>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Area</dt>
                    <dd class="font-semibold text-slate-900">{{ borough }}</dd>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Phone</dt>
                    <dd class="font-semibold text-teal-700">{{ phone || 'Contact for details' }}</dd>
                  </div>
                  <div class="flex justify-between py-2">
                    <dt class="text-slate-500 font-medium">Consultation Hours</dt>
                    <dd class="font-semibold text-slate-900">11:00 AM – 10:30 PM</dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-20 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Healthcare Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1 tracking-tight">Dental & Medical Services</h2>
            <p class="text-slate-600 mt-3 text-base">
              Providing essential primary dental consultations, health examinations, and general medical advice.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-500/50 transition-all shadow-xs">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold mb-5">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">General Dental Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Oral health checks, teeth cleaning guidance, preventative advice, and primary dental evaluations for all patient age groups.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-500/50 transition-all shadow-xs">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold mb-5">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Medical Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Outpatient medical advice, preliminary diagnostic assessments, health consultations, and patient care management.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-500/50 transition-all shadow-xs">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold mb-5">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Checkups</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Routine wellness reviews, symptom evaluations, and guidance for specialized treatment referrals when necessary.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-20 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Verified Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1 tracking-tight">Selected Reviews</h2>
            </div>
            <div class="flex items-center gap-3 bg-white px-5 py-3 rounded-xl border border-slate-200 shadow-xs">
              <div class="text-3xl font-extrabold text-slate-900">{{ reviewRating.toFixed(1) }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="text-xs text-slate-500 font-medium">Based on patient feedback</span>
              </div>
            </div>
          </div>

          <div v-if="selectedReviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in selectedReviews" :key="rev.id" class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.profilePic"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      class="size-10 rounded-full object-cover bg-slate-100"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-sm">
                      {{ rev.name.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm leading-tight">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-500">{{ rev.when }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>
                <blockquote class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </blockquote>
              </div>
              <div v-if="rev.authorUrl" class="mt-4 pt-3 border-t border-slate-100 text-right">
                <a :href="rev.authorUrl" target="_blank" rel="noopener noreferrer" class="text-xs text-teal-600 hover:underline inline-flex items-center gap-1 font-medium">
                  Verified Google Review
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-20 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-10">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Weekly Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1 tracking-tight">Opening & Clinic Hours</h2>
            <p class="text-slate-600 mt-2 text-sm">Consistent daily consultation schedule for patient convenience.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div
                v-for="item in hoursList"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="{ 'bg-teal-50/80 font-bold text-teal-950': item.day === currentDayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-semibold text-slate-800">{{ item.day }}</span>
                  <span v-if="item.day === currentDayName" class="px-2 py-0.5 rounded-full bg-teal-600 text-white text-[10px] uppercase font-bold tracking-wider">Today</span>
                </div>
                <span class="font-medium text-slate-700">{{ item.hours }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-16 sm:py-20 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Clinic Address</span>
              <h2 class="text-3xl font-extrabold text-slate-900 mt-1 tracking-tight">Find Our Clinic</h2>
              <p class="text-slate-600 mt-3 text-sm leading-relaxed">
                Located in Sector 36 D Landhi Town, Karachi. Visit us for primary dental care and outpatient health consultations.
              </p>

              <div class="mt-6 space-y-4 text-sm">
                <div class="p-4 rounded-xl bg-white border border-slate-200 flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="text-slate-600 text-xs mt-1 leading-relaxed">{{ address }}</p>
                  </div>
                </div>

                <div v-if="phone" class="p-4 rounded-xl bg-white border border-slate-200 flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900">Phone Contact</h3>
                    <p class="text-slate-600 text-xs mt-1">{{ phone }}</p>
                  </div>
                </div>
              </div>

              <div v-if="mapsLink" class="mt-6">
                <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm shadow-sm transition-all">
                  <UIcon name="i-lucide-map" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 bg-white overflow-hidden shadow-xs h-[380px] relative">
                <iframe
                  v-if="lat && lng"
                  title="Clinic Location Map"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                ></iframe>
                <div v-else class="h-full flex items-center justify-center p-6 text-center text-slate-500 text-sm">
                  <div class="max-w-xs">
                    <UIcon name="i-lucide-map-pin" class="size-8 text-teal-600 mx-auto mb-2" />
                    <p class="font-medium text-slate-800">{{ address }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-16 sm:py-20 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Patient Queries</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1 tracking-tight">Frequently Asked Questions</h2>
          </div>

          <div class="space-y-4">
            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What services does {{ title }} offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                We provide general dental consultations, routine oral evaluations, and outpatient medical clinic guidance.
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What are your clinic operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                The clinic is open 7 days a week from 11:00 AM to 10:30 PM (Monday through Sunday).
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Our clinic is situated at {{ address }}.
              </p>
            </details>

            <details v-if="phone" class="group p-5 rounded-xl bg-slate-50 border border-slate-200 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>How can I contact the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                You can reach us directly via phone at {{ phone }} or by sending an enquiry message through our website contact form.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-16 sm:py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Contact Details Column -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Get in Touch</span>
              <h2 class="text-3xl font-extrabold text-slate-900 mt-1 tracking-tight">Contact {{ title }}</h2>
              <p class="text-slate-600 mt-3 text-sm leading-relaxed">
                Have questions regarding consultations or visit timings? Contact us directly or send a message using the form.
              </p>

              <div class="mt-8 space-y-4">
                <div v-if="phone" class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Phone</h3>
                    <a :href="`tel:${phoneClean}`" class="text-sm font-semibold text-teal-700 hover:underline mt-0.5 block">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Clinic Location</h3>
                    <p class="text-slate-600 text-xs mt-0.5 leading-relaxed">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Clinic Hours</h3>
                    <p class="text-slate-600 text-xs mt-0.5">Monday – Sunday: 11:00 AM – 10:30 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">Fill out the form below to prepare an email message directly to our clinic staff.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="form-website">Website</label>
                    <input id="form-website" type="text" v-model="formState.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-name" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-name"
                        type="text"
                        v-model="formState.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Full Name"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      />
                    </div>

                    <div>
                      <label for="contact-email" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        type="email"
                        v-model="formState.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                    />
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-bold uppercase text-slate-700 mb-1">
                      Your Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we assist you?"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 resize-y"
                    ></textarea>
                  </div>

                  <!-- Error Alert -->
                  <div v-if="formErrorMessage" class="p-3 rounded-lg bg-red-50 border border-red-200 text-red-700 text-xs font-medium" role="alert">
                    {{ formErrorMessage }}
                  </div>

                  <!-- Submit Button & Disclaimer -->
                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-teal-600 hover:bg-teal-700 disabled:opacity-50 text-white font-bold text-sm shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Prepare Email Message</span>
                    </button>
                    <p class="text-[11px] text-slate-500 mt-2 text-center">
                      This form opens your default email client with your message ready to send.
                    </p>
                  </div>

                  <!-- Feedback Message -->
                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-xs leading-relaxed" aria-live="polite">
                    Your email app should have opened. If it did not open automatically, please contact us directly by phone or call {{ phone }}.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-12 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          <div class="md:col-span-2">
            <span class="text-lg font-bold text-white block">{{ title }}</span>
            <span class="text-xs text-teal-400 uppercase font-semibold tracking-wider block mt-0.5">{{ category }} & Medical Clinic</span>
            <p class="text-slate-400 text-xs mt-3 max-w-md leading-relaxed">
              Providing outpatient dental evaluations and medical consultation services in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Quick Navigation</h4>
            <ul class="space-y-2 text-xs text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Schedule</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Clinic Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Contact Summary</h4>
            <p class="text-xs text-slate-400 leading-relaxed mb-2">{{ address }}</p>
            <p v-if="phone" class="text-xs font-semibold text-teal-400">{{ phone }}</p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Dental & Outpatient Medical Clinic in {{ city }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="flex items-center gap-3">
        <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-teal-600 text-white font-bold text-sm shadow-xs">
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Clinic</span>
        </a>
        <a v-if="mapsLink" :href="mapsLink" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs">
          <UIcon name="i-lucide-map-pin" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
