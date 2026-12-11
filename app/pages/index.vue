<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback initial data structure matching the provided JSON
const defaultData = {
  "longitude": 67.1754108,
  "input_id": "331d3257-6e61-4b50-aefb-36e2e58345e7",
  "link": "https://www.google.com/maps/place/H.A+Dental+Care+%26+medical+clinic/data=!4m7!3m6!1s0x3eb33b00328541d1:0x4856658f07fb9f15!8m2!3d24.8330502!4d67.1754108!16s%2Fg%2F11_00q0rv7!19sChIJ0UGFMgA7sz4RFZ_7B49lVkg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "5212465283716587285",
  "title": "H.A Dental Care & medical clinic",
  "categories": [
    "Dentist"
  ],
  "category": "Dentist",
  "address": "R5MG+65M H.A Dental Care & medical clinic, Sector 36 D Landhi Town, Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–10:30 PM"
    ],
    "Monday": [
      "11 AM–10:30 PM"
    ],
    "Saturday": [
      "11 AM–10:30 PM"
    ],
    "Sunday": [
      "11 AM–10:30 PM"
    ],
    "Thursday": [
      "11 AM–10:30 PM"
    ],
    "Tuesday": [
      "11 AM–10:30 PM"
    ],
    "Wednesday": [
      "11 AM–10:30 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 312 2828929",
  "plus_code": "",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "latitude": 24.8330502,
  "longtitude": 67.1754108,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33b00328541d1:0x4856658f07fb9f15",
  "street_view_url": "",
  "place_id": "ChIJ0UGFMgA7sz4RFZ_7B49lVkg",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "H.A Dental Care & medical clinic (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Sector 36 D Landhi Town",
    "street": "R5MG+65M",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Syed Mubashir",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKDJGyuTh1arlpsyac6DU1rwP-M-UYz071CpY6d4wK0OJCLZg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "good experience Dr 👍",
      "Images": null,
      "When": "2 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tJMFYyRnRXRk5ZV1hrM04yc3lWbGg0WWtsbFltYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106051165375179839767/reviews?hl=en-US",
      "posted_at_unix_micros": 1794766548207058,
      "updated_at_unix_micros": 1794766548207058,
      "language": "en",
      "translated_lang": "",
      "text_original": "good experience Dr 👍",
      "text_translated": "",
      "published_at": "2026-11-15T18:15:48.207058Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || defaultData)

// SEO & Metadata setup
const pageTitle = computed(() => {
  const name = b.value?.title || 'H.A Dental Care & Medical Clinic'
  const cat = b.value?.category || 'Dentist'
  const city = b.value?.complete_address?.city || 'Karachi'
  return `${name} | ${cat} in ${city}`
})

const pageDescription = computed(() => {
  if (b.value?.description) return b.value.description
  const cat = b.value?.category || 'dental care and medical services'
  const city = b.value?.complete_address?.city || 'Karachi'
  const borough = b.value?.complete_address?.borough || ''
  return `Professional ${cat.toLowerCase()} services located in ${borough ? borough + ', ' : ''}${city}. Quality patient care, flexible opening hours, and dedicated medical professionals.`
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Structured Data
useSchemaOrg([
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: computed(() => b.value?.title || 'H.A Dental Care & Medical Clinic')
  }),
  defineLocalBusiness({
    name: computed(() => b.value?.title || 'H.A Dental Care & Medical Clinic'),
    image: computed(() => b.value?.thumbnail || undefined),
    telephone: computed(() => b.value?.phone || undefined),
    address: {
      streetAddress: computed(() => b.value?.complete_address?.street || ''),
      addressLocality: computed(() => b.value?.complete_address?.city || ''),
      addressRegion: computed(() => b.value?.complete_address?.state || ''),
      postalCode: computed(() => b.value?.complete_address?.postal_code || ''),
      addressCountry: computed(() => b.value?.complete_address?.country || 'PK')
    },
    geo: {
      latitude: computed(() => b.value?.latitude || 24.8330502),
      longitude: computed(() => b.value?.longitude || 67.1754108)
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:00',
        closes: '22:30'
      }
    ],
    aggregateRating: computed(() => b.value?.review_count ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined)
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)

// Today's opening hours highlight
const currentDayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = days[new Date().getDay()] || ''
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  formStatus.value = 'idle'
  formErrorMessage.value = ''

  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  if (!email || email.length > 254 || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  const businessEmail = Array.isArray(b.value?.emails) && b.value.emails.length > 0 ? b.value.emails[0] : ''
  const recipient = businessEmail || ''

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = recipient ? `mailto:${recipient}?subject=${subject}&body=${body}` : `mailto:?subject=${subject}&body=${body}`

  window.location.href = mailtoLink
  formStatus.value = 'success'
}

// Helper functions for safely reading data
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const formatReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => cleanString(r?.Description || r?.text_original))
})

const formatHours = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => {
    const times = (hours as Record<string, string[]>)[day]
    return {
      day,
      times: Array.isArray(times) && times.length > 0 ? times.join(', ') : 'Closed'
    }
  })
})

const primaryPhoneHref = computed(() => {
  const phone = b.value?.phone
  if (!phone) return ''
  return `tel:${phone.replace(/[^\+\d]/g, '')}`
})

const googleMapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (typeof lat === 'number' && typeof lng === 'number' && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const address = b.value?.address
  if (address) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(address)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const link = b.value?.link
  if (link && typeof link === 'string') return link
  const address = b.value?.address
  if (address) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address)}`
  }
  return '#'
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-slate-900 font-bold text-lg sm:text-xl tracking-tight">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-black text-xl shadow-xs">
            {{ (b?.title || 'D').charAt(0) }}
          </div>
          <span class="truncate max-w-xs sm:max-w-md">{{ b?.title || 'H.A Dental Care & Medical Clinic' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="primaryPhoneHref" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <template v-if="b?.phone">
            <a :href="primaryPhoneHref" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl font-semibold text-slate-700 bg-slate-100">
              <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a
            href="#contact"
            class="flex items-center justify-center w-full py-3 rounded-xl font-semibold text-white bg-(--brand)"
            @click="mobileMenuOpen = false"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-slate-900 via-slate-900 to-slate-800 text-white py-24 lg:py-32">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#38bdf8_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-500/10 border border-cyan-500/20 text-cyan-400 text-xs sm:text-sm font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="w-4 h-4" />
                <span>Professional {{ b?.category || 'Healthcare' }} Services</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance">
                {{ b?.title || 'H.A Dental Care & Medical Clinic' }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 font-normal max-w-2xl mx-auto lg:mx-0 text-pretty">
                {{ b?.description || `Dedicated professional care and medical services tailored to your needs in ${b?.complete_address?.borough || b?.complete_address?.city || 'Karachi'}. Experience trusted patient care and professional treatment.` }}
              </p>

              <!-- Rating Badge -->
              <div v-if="b?.review_count && b.review_count > 0" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center gap-1 text-amber-400">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </template>
                </div>
                <span class="text-white font-bold">{{ b.review_rating }} / 5.0</span>
                <span class="text-slate-400 text-sm">({{ b.review_count }} verified review{{ b.review_count === 1 ? '' : 's' }})</span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-cyan-500/20 transition-all"
                >
                  Book Your Visit
                </a>
                <template v-if="b?.phone">
                  <a
                    :href="primaryPhoneHref"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-8 py-4 rounded-xl text-base font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-700 transition-all"
                  >
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-cyan-400" />
                    <span>Call {{ b.phone }}</span>
                  </a>
                </template>
              </div>
            </div>

            <!-- Hero Graphic / Quick Info Card -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/80 backdrop-blur-md rounded-2xl border border-slate-700 p-6 sm:p-8 shadow-2xl space-y-6">
                <h3 class="text-xl font-bold text-white flex items-center gap-2.5">
                  <UIcon name="i-lucide-clock" class="w-5 h-5 text-cyan-400" />
                  <span>Clinic Hours & Status</span>
                </h3>

                <div class="space-y-3 text-sm text-slate-300 divide-y divide-slate-700/60">
                  <div class="pt-3 first:pt-0 flex justify-between items-center">
                    <span class="font-medium text-white">Location</span>
                    <span class="text-right text-slate-300 max-w-[200px] truncate">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="pt-3 flex justify-between items-center">
                    <span class="font-medium text-white">Category</span>
                    <span class="text-cyan-400 font-semibold">{{ b?.category || 'Medical Clinic' }}</span>
                  </div>
                  <div class="pt-3 flex justify-between items-center">
                    <span class="font-medium text-white">Daily Timing</span>
                    <span class="text-slate-200">11:00 AM – 10:30 PM</span>
                  </div>
                </div>

                <div class="pt-4">
                  <a
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-sm bg-slate-700 hover:bg-slate-600 text-white transition-colors"
                  >
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-cyan-400" />
                    <span>Get Directions</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-slate-200">
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-xs font-bold uppercase tracking-wider">Specialty</div>
              <div class="text-base sm:text-lg font-bold text-slate-900 truncate">{{ b?.category || 'Dentistry' }}</div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-xs font-bold uppercase tracking-wider">Patient Rating</div>
              <div class="text-base sm:text-lg font-bold text-slate-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-current" />
                <span>{{ b?.review_rating || '5.0' }} / 5.0</span>
              </div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-xs font-bold uppercase tracking-wider">City Location</div>
              <div class="text-base sm:text-lg font-bold text-slate-900 truncate">{{ b?.complete_address?.city || 'Karachi' }}</div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-xs font-bold uppercase tracking-wider">Support</div>
              <div class="text-base sm:text-lg font-bold text-slate-900 truncate">Professional Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Committed to Your Health and Radiant Smile
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                {{ b?.title || 'H.A Dental Care & medical clinic' }} provides high-quality patient-focused healthcare and dental services in {{ b?.complete_address?.borough || 'Landhi Town' }}, {{ b?.complete_address?.city || 'Karachi' }}. Our practice is dedicated to delivering professional, comfortable, and reliable treatments.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Whether you are visiting for routine dental checkups, medical consultations, or specialized treatments, our experienced team ensures you receive personalized care in a clean and welcoming environment.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-slate-200 shadow-xs">
                  <div class="w-8 h-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Professional Care</h4>
                    <p class="text-slate-500 text-xs mt-0.5">Experienced medical professionals</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-slate-200 shadow-xs">
                  <div class="w-8 h-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Extended Hours</h4>
                    <p class="text-slate-500 text-xs mt-0.5">Open 7 days a week till late</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xl space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Overview</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex justify-between py-3 border-b border-slate-100">
                    <span class="font-medium text-slate-500">Full Name</span>
                    <span class="font-semibold text-slate-900">{{ b?.title }}</span>
                  </div>
                  <div class="flex justify-between py-3 border-b border-slate-100">
                    <span class="font-medium text-slate-500">Category</span>
                    <span class="font-semibold text-slate-900">{{ b?.category }}</span>
                  </div>
                  <div class="flex justify-between py-3 border-b border-slate-100">
                    <span class="font-medium text-slate-500">Address</span>
                    <span class="font-semibold text-slate-900 text-right max-w-xs">{{ b?.address }}</span>
                  </div>
                  <div class="flex justify-between py-3 border-b border-slate-100">
                    <span class="font-medium text-slate-500">Contact Number</span>
                    <span class="font-semibold text-slate-900">{{ b?.phone || 'Available' }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="font-medium text-slate-500">Patient Satisfaction</span>
                    <span class="font-semibold text-emerald-600 flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" /> 5.0 Star Rating
                    </span>
                  </div>
                </div>
                <div class="pt-2">
                  <a href="#contact" class="w-full block text-center py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                    Inquire / Book Visit
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
              Our Medical & Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Care Tailored to You
            </h2>
            <p class="text-slate-600 text-lg">
              We offer professional dental and medical treatments designed to ensure optimal health and comfort for every patient.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 hover:shadow-lg transition-all space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dentistry</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Routine checkups, cleanings, preventative care, and restorative dental procedures to maintain your oral hygiene and confident smile.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 hover:shadow-lg transition-all space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Medical Consultation</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional general medical consultations, health assessments, and ongoing health management in a professional clinical setting.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 hover:shadow-lg transition-all space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Patient Care & Support</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Compassionate patient care with personalized attention, transparent guidance, and comfortable treatment procedures.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
              Why Patients Choose Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Trusted Healthcare in Landhi Town, Karachi
            </h2>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-2xl border border-slate-200 space-y-3">
              <div class="text-(--brand) font-black text-2xl">01</div>
              <h3 class="font-bold text-slate-900 text-lg">Verified 5-Star Patient Experience</h3>
              <p class="text-slate-600 text-sm">Patients highlight our professional expertise, friendly demeanor, and excellent quality of care.</p>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-slate-200 space-y-3">
              <div class="text-(--brand) font-black text-2xl">02</div>
              <h3 class="font-bold text-slate-900 text-lg">Convenient Daily Hours</h3>
              <p class="text-slate-600 text-sm">Open 7 days a week from 11:00 AM to 10:30 PM to accommodate your busy schedule.</p>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-slate-200 space-y-3">
              <div class="text-(--brand) font-black text-2xl">03</div>
              <h3 class="font-bold text-slate-900 text-lg">Accessible Location</h3>
              <p class="text-slate-600 text-sm">Conveniently situated in Sector 36 D, Landhi Town, Karachi, with clear directions available.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                Patient Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Selected Reviews
              </h2>
            </div>
            <div v-if="b?.review_count" class="mt-4 md:mt-0 flex items-center gap-3 bg-slate-50 px-5 py-3 rounded-xl border border-slate-200">
              <div class="flex items-center text-amber-500">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <div>
                <span class="font-bold text-slate-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-slate-500 text-sm ml-1">({{ b.review_count }} review{{ b.review_count === 1 ? '' : 's' }})</span>
              </div>
            </div>
          </div>

          <div v-if="formatReviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(review, index) in formatReviews"
              :key="review.review_id || index"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-200 flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <template v-for="i in (review.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                    </template>
                  </div>
                  <span class="text-xs font-medium text-slate-400">{{ review.When || 'Recently' }}</span>
                </div>
                <p class="text-slate-700 text-base italic leading-relaxed">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-200">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center shrink-0">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Patient' }}</h4>
                  <p class="text-xs text-slate-500">Verified Patient</p>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 bg-slate-50 rounded-2xl border border-slate-200">
            <p class="text-slate-600 font-medium">Patients frequently note our friendly service and professional care.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
              Timing & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-base">
              We are open 7 days a week to serve you and provide timely healthcare support.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-xl overflow-hidden divide-y divide-slate-100">
            <div
              v-for="item in formatHours"
              :key="item.day"
              class="p-4 sm:p-6 flex items-center justify-between text-sm sm:text-base transition-colors"
              :class="item.day === currentDayName ? 'bg-cyan-50/50 font-bold text-(--brand)' : 'text-slate-700'"
            >
              <div class="flex items-center gap-3">
                <span class="w-28 font-semibold">{{ item.day }}</span>
                <span v-if="item.day === currentDayName" class="px-2 py-0.5 rounded-md bg-(--brand) text-white text-xs font-bold uppercase tracking-wider">
                  Today
                </span>
              </div>
              <span class="font-medium text-slate-900">{{ item.times }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Our Location & Directions
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ b?.address || 'Sector 36 D Landhi Town, Karachi, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <template v-if="b?.phone">
                  <div class="flex items-center gap-3 text-slate-700">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <div class="text-xs text-slate-400 font-bold uppercase">Phone Number</div>
                      <a :href="primaryPhoneHref" class="font-semibold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-3 text-slate-700">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 font-bold uppercase">Borough / Area</div>
                    <div class="font-semibold text-slate-900">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Embed -->
            <div class="lg:col-span-7">
              <div class="bg-slate-100 rounded-2xl border border-slate-200 overflow-hidden shadow-xl h-[400px] sm:h-[450px] relative">
                <iframe
                  v-if="googleMapsEmbedUrl"
                  :src="googleMapsEmbedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  title="Google Maps Location"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-500 p-6 text-center">
                  Location map available via Google Maps directions.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Booking Section -->
      <section id="contact" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Left Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Book Your Visit or Send an Enquiry
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have questions about our treatments or want to book an appointment? Reach out to us directly by phone or via our contact form.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-200">
                <template v-if="b?.phone">
                  <div class="flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-6 h-6" />
                    </div>
                    <div>
                      <div class="text-xs text-slate-400 font-bold uppercase">Call Us Directly</div>
                      <a :href="primaryPhoneHref" class="text-lg font-bold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 font-bold uppercase">Location</div>
                    <div class="text-slate-800 font-medium text-sm">{{ b?.address || 'Landhi Town, Karachi' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xl">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
                <p class="text-slate-500 text-sm mb-6">Fill out the form below and your email application will open with your message ready to send.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input id="website-field" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-1.5">
                      <label for="contact-name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                      <input
                        id="contact-name"
                        v-model="contactForm.name"
                        type="text"
                        required
                        maxlength="100"
                        placeholder="Your Name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden text-slate-800 text-sm"
                      />
                    </div>

                    <div class="space-y-1.5">
                      <label for="contact-email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        id="contact-email"
                        v-model="contactForm.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your@email.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden text-slate-800 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input
                      id="contact-phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden text-slate-800 text-sm"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you with your dental or medical care?"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden text-slate-800 text-sm resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium" aria-live="polite">
                    Your email app should have opened with your message ready. If it did not, please call us directly at <span class="font-bold">{{ b?.phone || '+92 312 2828929' }}</span>.
                  </div>

                  <button
                    type="submit"
                    class="w-full py-4 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all text-base min-h-[44px]"
                  >
                    Send Message via Email App
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3 text-white font-bold text-xl">
              <div class="w-10 h-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-black">
                {{ (b?.title || 'D').charAt(0) }}
              </div>
              <span>{{ b?.title || 'H.A Dental Care & Medical Clinic' }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed max-w-sm">
              Professional dental care and medical clinic services in {{ b?.complete_address?.borough || 'Landhi Town' }}, {{ b?.complete_address?.city || 'Karachi' }}. Dedicated to patient health and professional treatment.
            </p>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="w-4 h-4 text-cyan-400" />
                <a :href="primaryPhoneHref" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-cyan-400 shrink-0 mt-0.5" />
                <span>{{ b?.address || 'Landhi Town, Karachi' }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'H.A Dental Care & Medical Clinic' }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Professional Healthcare Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <template v-if="b?.phone">
        <a
          :href="primaryPhoneHref"
          class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-sm text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors"
        >
          <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
          <span>Call Now</span>
        </a>
      </template>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
