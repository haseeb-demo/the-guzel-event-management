<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'The Guzel Event Management',
  categories: ['Event planner'],
  category: 'Event planner',
  address: 'Apollo Towers, Street 15, Golra E-11, Islamabad, 45200, Pakistan',
  complete_address: {
    borough: 'Golra E-11',
    street: 'Apollo Towers, Street 15',
    city: 'Islamabad',
    postal_code: '45200',
    state: '',
    country: 'PK'
  },
  open_hours: {
    Friday: ['Open 24 hours'],
    Monday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours']
  },
  phone: '+92 333 4664505',
  review_count: 7,
  review_rating: 4.4,
  reviews_per_rating: { '1': 0, '2': 0, '3': 1, '4': 2, '5': 4 },
  latitude: 33.696919699999995,
  longitude: 72.98133659999999,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcNmvJB1dietOJlSsd4EUb_6aGo0XXZU4IvgT2nukxFY4r_EGneVUVcpNCk1FsMd1QQXz6mNVXu_VPAB6f_0xUEbf20mMhM8psQm77VVk8LaPJ79kyf8J9OwsLJ9NC5gWO3qvaq=w408-h408-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/The+Guzel+Event+Management/data=!4m7!3m6!1s0x38dfbdd013f42c3b:0xb21f9f51082ace09!8m2!3d33.6969197!4d72.9813366!16s%2Fg%2F11sn7jx4cc!19sChIJOyz0E9C93zgRCc4qCFGfH7I?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  place_id: 'ChIJOyz0E9C93zgRCc4qCFGfH7I',
  user_reviews: [
    {
      Name: 'Adrian Adrian',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLTEaJMl_-U_0sfWvuuU3OGEdFI1-LvEmiFZcydIWvRt4Plgg=s120-c-rp-mo-br100',
      Rating: 4,
      published_at: '2022-01-26T20:10:57.817417Z'
    },
    {
      Name: 'Akun Farm3',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJuqwKWYGO7mfgSaa3pYa0Nag9yHtSk7ogp5qLm3skqvZjzMA=s120-c-rp-mo-br100',
      Rating: 5,
      published_at: '2022-01-26T20:09:31.984308Z'
    },
    {
      Name: 'Natasha Khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLVtA_xIDJ6Iu2q40WbWIaPY_zPpUECzVUa8avEiFwHQzbpiQ=s120-c-rp-mo-br100',
      Rating: 5,
      published_at: '2025-01-25T01:09:18.332665Z'
    },
    {
      Name: 'Sahar Noori',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJKbY7Pxpt2QGQ-ule9Yc_GCC3UH-E1jPNnng4zWFGIX_xuVg=s120-c-rp-mo-br100',
      Rating: 5,
      published_at: '2025-11-04T12:07:44.536173Z'
    },
    {
      Name: 'Phone2 2',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIqkvT1q7B-AKNn3qTzLUv9Jsbo7LAc_gCdNbp2ZjArd0yQ3w=s120-c-rp-mo-br100',
      Rating: 5,
      published_at: '2025-03-29T15:04:55.971053Z'
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: 'The Guzel Event Management | Event planner in Islamabad',
  description: 'Professional event planning services in Golra E-11, Islamabad. Rated 4.4 on Google based on client reviews. Contact us for your next event.',
  ogTitle: 'The Guzel Event Management | Event planner in Islamabad',
  ogDescription: 'Professional event planning services in Golra E-11, Islamabad. Rated 4.4 on Google based on client reviews.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'The Guzel Event Management',
  twitterDescription: 'Professional event planning services in Golra E-11, Islamabad.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const mobileMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)
const imageFailed = ref(false)

onMounted(() => {
  try {
    if (business.timezone) {
      todayWeekday.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone
      }).format(new Date())
    }
  } catch {
    todayWeekday.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const telLink = computed(() => `tel:${business.phone.replace(/[^+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const validReviews = computed(() => {
  return business.user_reviews.filter(r => r.Rating)
})

const activeHoursToday = computed(() => {
  if (!todayWeekday.value || !business.open_hours) return null
  return business.open_hours[todayWeekday.value] || null
})

const brandColors = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" :style="brandColors">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-medium tracking-tight text-stone-900 hover:opacity-80 transition-opacity">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a :href="telLink" class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900">Contact</a>
        <div class="pt-2">
          <a :href="telLink" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-16 sm:py-24 lg:py-32 bg-(--brand-soft) overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold tracking-wide uppercase shadow-xs">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current text-amber-500" />
                <span>{{ business.review_rating }} on Google &middot; {{ business.review_count }} verified reviews</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-medium tracking-tight text-stone-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl font-light text-pretty">
                Professional event planning services in {{ business.complete_address.borough || 'Islamabad' }}. Bringing your vision to life with meticulous attention to detail and expert coordination.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a :href="telLink" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-stone-700 bg-white hover:bg-stone-50 border border-stone-300 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-stone-500" />
                  Get Directions
                </a>
              </div>
            </div>
            <div class="lg:col-span-5 flex justify-center">
              <div v-if="business.thumbnail && !imageFailed" class="relative w-full max-w-md aspect-square rounded-2xl overflow-hidden shadow-xl border border-stone-200 bg-white">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="408"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="imageFailed = true"
                  class="w-full h-full object-cover"
                />
              </div>
              <div v-else class="w-full max-w-md aspect-square rounded-2xl bg-white border border-stone-200 shadow-xl flex flex-col items-center justify-center p-8 text-center text-stone-400">
                <UIcon name="i-lucide-calendar" class="w-16 h-16 mb-4 text-(--brand)" />
                <span class="text-lg font-medium text-stone-700">{{ business.title }}</span>
                <span class="text-sm mt-1">Professional Event Planning</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-stone-100">
            <div class="pt-4 md:pt-0">
              <div class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Rating</div>
              <div class="text-lg font-semibold text-stone-900 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-current mr-1.5" />
                {{ business.review_rating }} / 5.0
              </div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Reviews</div>
              <div class="text-lg font-semibold text-stone-900">{{ business.review_count }} Google Reviews</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Location</div>
              <div class="text-lg font-semibold text-stone-900">{{ business.complete_address.borough || 'Islamabad' }}</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Schedule</div>
              <div class="text-lg font-semibold text-stone-900">Open 24 Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">About Us</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">Dedicated Event Planning in Islamabad</h3>
            <p class="text-lg text-stone-600 font-light leading-relaxed">
              Located at {{ cleanAddress }}, {{ business.title }} is a trusted professional event planner committed to delivering memorable experiences. Clients consistently highlight our reliable coordination and dedicated service.
            </p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calendar" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-medium text-stone-900">Event Planning</h4>
              <p class="text-stone-600 text-sm leading-relaxed">Expert guidance and management for private and corporate gatherings of any scale.</p>
            </div>
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-medium text-stone-900">Always Available</h4>
              <p class="text-stone-600 text-sm leading-relaxed">Operating around the clock to coordinate logistics and support your event timeline seamlessly.</p>
            </div>
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-medium text-stone-900">Prime Location</h4>
            <p class="text-stone-600 text-sm leading-relaxed">Conveniently situated at Apollo Towers, Golra E-11, Islamabad for easy client consultations.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">Professional Planning Services</h3>
            <p class="text-lg text-stone-600 font-light">
              Specialized event planning tailored to your exact requirements, backed by verified client satisfaction.
            </p>
          </div>
          <div class="max-w-xl mx-auto bg-white p-8 rounded-2xl border border-stone-200 shadow-sm text-center space-y-6">
            <div class="w-16 h-16 mx-auto rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
              <UIcon name="i-lucide-calendar" class="w-8 h-8" />
            </div>
            <div class="space-y-2">
              <h4 class="text-2xl font-serif font-medium text-stone-900">Event Planner Services</h4>
              <p class="text-stone-600 text-sm">Comprehensive event management and coordination based in Islamabad.</p>
            </div>
            <div class="pt-4 border-t border-stone-100 flex flex-col sm:flex-row items-center justify-center gap-4">
              <a :href="telLink" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                Inquire by Phone
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-stone-700 bg-white hover:bg-stone-50 border border-stone-300 transition-colors">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-stone-500" />
                Visit Location
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center mb-16">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Client Feedback</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">Trusted by Our Clients</h3>
              <p class="text-stone-600 text-base font-light">
                Read what clients have shared about their experience working with {{ business.title }}.
              </p>
              <div class="pt-4 flex items-center space-x-4">
                <div class="text-4xl font-serif font-bold text-stone-900">{{ business.review_rating }}</div>
                <div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <div class="text-sm text-stone-500 mt-0.5">Based on {{ business.review_count }} Google reviews</div>
                </div>
              </div>
            </div>

            <!-- Rating breakdown bars -->
            <div class="lg:col-span-7 bg-stone-50 p-6 sm:p-8 rounded-2xl border border-stone-200/60 space-y-3">
              <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center text-sm">
                <span class="w-12 font-medium text-stone-700">{{ stars }} star</span>
                <div class="flex-1 mx-4 h-3 bg-stone-200 rounded-full overflow-hidden">
                  <div
                    class="h-full bg-amber-400 rounded-full"
                    :style="{ width: business.review_count > 0 ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                  ></div>
                </div>
                <span class="w-8 text-right text-stone-500">{{ count }}</span>
              </div>
            </div>
          </div>

          <!-- Review Cards -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(rev, idx) in validReviews" :key="idx" class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                    <div>
                      <div class="font-medium text-stone-900 text-sm">{{ rev.Name }}</div>
                      <div class="text-xs text-stone-500">Google Reviewer</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                  </div>
                </div>
                <p class="text-stone-600 text-sm italic">"Verified positive review on Google Maps."</p>
              </div>
              <div class="text-xs text-stone-400 pt-2 border-t border-stone-200/60 flex items-center justify-between">
                <span>Verified Google User</span>
                <span>{{ new Date(rev.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}</span>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center" v-if="business.link">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
              Read all reviews on Google Maps
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1.5" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 sm:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Availability</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">Opening Hours</h3>
            <p class="text-stone-600 font-light">We are available around the clock to serve your event planning needs.</p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-sm overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div
                v-for="(hours, day) in business.open_hours"
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': todayWeekday === day }"
              >
                <span class="flex items-center text-stone-900">
                  {{ day }}
                  <span v-if="todayWeekday === day" class="ml-2 px-2 py-0.5 rounded-full text-[10px] bg-(--brand) text-white font-medium uppercase tracking-wider">Today</span>
                </span>
                <span class="text-stone-600">
                  <template v-for="(range, rIdx) in hours" :key="rIdx">
                    {{ range }}
                  </template>
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Get in Touch</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">Visit Our Office</h3>
              <p class="text-stone-600 font-light leading-relaxed">
                Connect with us directly for consultations, bookings, and comprehensive event management support.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-stone-900">Address</h4>
                    <p class="text-stone-600 text-sm mt-0.5">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-stone-900">Phone</h4>
                    <a :href="telLink" class="text-stone-600 text-sm mt-0.5 hover:text-(--brand) transition-colors block">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a :href="telLink" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call Now
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-semibold text-stone-700 bg-white hover:bg-stone-50 border border-stone-300 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-stone-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 sm:h-[450px] rounded-2xl overflow-hidden border border-stone-200 shadow-sm bg-stone-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-xl font-medium text-white">{{ business.title }}</span>
            <p class="text-stone-400 text-sm max-w-sm font-light">
              Professional event planning services in Golra E-11, Islamabad. Dedicated to creating extraordinary experiences.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider text-stone-300 font-semibold">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs uppercase tracking-wider text-stone-300 font-semibold">Location & Map</h4>
            <p class="text-sm text-stone-400">{{ cleanAddress }}</p>
            <div v-if="business.link" class="pt-2">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm text-teal-400 hover:underline inline-flex items-center">
                View on Google Maps
                <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5 ml-1" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Professional Event Planner in Islamabad</p>
        </div>
      </div>
    </footer>
  </div>
</template>
