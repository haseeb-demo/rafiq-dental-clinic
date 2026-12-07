<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const title = computed(() => b.value?.title || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const category = computed(() => b.value?.category || 'Dentist')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} located in ${city.value}. Committed to your oral health and smile.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional dental care services at ${title.value} located in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: `Professional dental care services at ${title.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

const navOpen = ref(false)
const today = ref<number | null>(null)

onMounted(() => {
  today.value = new Date().getDay()
})

const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '',
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error'
})

function submitContact() {
  if (contactForm.website) return
  contactForm.status = 'sending'
  const mailto = `mailto:${encodeURIComponent('rafiqdentalclinic@example.com')}` +
    `?subject=${encodeURIComponent('Enquiry via Website')}` +
    `&body=${encodeURIComponent(`Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone}\n\nMessage:\n${contactForm.message}`)}`
  
  window.location.href = mailto
  contactForm.status = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border rounded">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ title }}</a>
        <div class="hidden md:flex gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>
        <UButton to="tel:+923422783218" label="Call Now" size="lg" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)" />
        <button class="md:hidden p-2" @click="navOpen = !navOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-20 sm:py-32 px-4 text-center">
        <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6 text-balance">{{ title }}</h1>
        <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Expert dental care for your family in {{ city }}. Dedicated to healthy smiles.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <UButton label="Book an Appointment" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)" />
          <UButton to="#contact" variant="outline" label="Get in Touch" size="xl" />
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
          <p class="text-lg text-slate-700 leading-relaxed">
            Welcome to {{ title }}. We provide comprehensive dental services to patients in {{ city }}. 
            Our team is committed to providing a comfortable and professional environment for all your dental needs.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold mb-12">Selected reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in b?.user_reviews?.slice(0, 3)" :key="rev.review_id" class="p-6 border rounded-xl shadow-xs">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-sm text-slate-500">{{ rev.When }}</p>
                </div>
              </div>
              <div class="flex gap-1 mb-2">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="n <= (rev.Rating || 0) ? 'text-amber-400' : 'text-slate-300'" class="size-4" />
              </div>
              <p class="text-slate-700">{{ rev.text_original || rev.Description || 'Excellent service!' }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4 text-lg">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.address || 'Karachi, Pakistan' }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone || '+92 342 2783218' }}</p>
            </div>
          </div>
          <form @submit.prevent="submitContact" class="bg-white p-8 rounded-2xl shadow-sm border">
            <input type="hidden" name="website" v-model="contactForm.website" tabindex="-1" aria-hidden="true" autocomplete="off" />
            <div class="space-y-4">
              <div>
                <label for="name" class="block text-sm font-medium mb-1">Name</label>
                <input id="name" v-model="contactForm.name" required maxlength="100" class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium mb-1">Email</label>
                <input id="email" type="email" v-model="contactForm.email" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea id="message" v-model="contactForm.message" required maxlength="2000" rows="4" class="w-full p-3 border rounded-lg"></textarea>
              </div>
              <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
              <UButton type="submit" label="Open Email App" :loading="contactForm.status === 'sending'" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark)" />
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-slate-100 text-center">
      <p class="text-slate-600">&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+923422783218" icon="i-lucide-phone" label="Call" class="flex-1 justify-center bg-(--brand)" />
      <UButton to="#contact" icon="i-lucide-mail" label="Message" class="flex-1 justify-center bg-(--brand)" />
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
