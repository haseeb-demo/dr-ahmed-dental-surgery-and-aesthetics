<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental surgery and aesthetics in Burns Road, Karachi. Providing expert dental care and aesthetic treatments.',
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: 'Professional dental surgery and aesthetics in Burns Road, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const sections = [
  { id: 'about', label: 'About' },
  { id: 'hours', label: 'Hours' },
  { id: 'location', label: 'Location' },
  { id: 'contact', label: 'Contact' }
]

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const addressStr = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'success'>('idle')

function handleSubmit() {
  if (contactForm.website) return
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone}\n\nMessage:\n${contactForm.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-bold text-lg tracking-tight truncate max-w-[60%]">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand)">{{ s.label }}</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden border-t border-stone-100 bg-white p-4 space-y-2">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="block py-2 font-medium" @click="isMobileMenuOpen = false">{{ s.label }}</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 md:py-32 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6 text-pretty">{{ b?.title }}</h1>
        <p class="text-xl text-stone-600 mb-8 max-w-2xl mx-auto">{{ b?.category }} in {{ b?.complete_address?.city || 'Karachi' }}</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="lg" icon="i-lucide-phone" color="teal">Call Now</UButton>
          <UButton href="#contact" variant="outline" size="lg" color="teal">Send Enquiry</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">Professional Dental Care</h2>
          <p class="text-lg leading-relaxed text-stone-700">Providing comprehensive dental surgery and aesthetic treatments in the heart of Karachi. We are committed to your smile and oral health in a comfortable and welcoming environment.</p>
        </div>
      </section>

      <section id="hours" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-10">Opening Hours</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between border-b border-stone-100 py-2">
            <span class="font-medium">{{ day }}</span>
            <span class="text-stone-600">{{ hours.join(', ') }}</span>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 bg-stone-50">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">Visit Us</h2>
          <p class="text-lg mb-4">{{ addressStr }}</p>
          <UButton :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`" target="_blank" variant="soft" icon="i-lucide-map-pin">Get Directions</UButton>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-10">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-4">
            <p><strong>Phone:</strong> {{ b?.phone }}</p>
            <p><strong>Address:</strong> {{ addressStr }}</p>
            <p class="text-sm italic">This form opens your email app with your message ready to send.</p>
          </div>
          <form @submit.prevent="handleSubmit" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" v-model="contactForm.website" aria-hidden="true">
            <div>
              <label class="block text-sm font-medium mb-1" for="name">Name</label>
              <input id="name" v-model="contactForm.name" required class="w-full p-2 border border-stone-300 rounded-md" autocomplete="name">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="email">Email</label>
              <input id="email" type="email" v-model="contactForm.email" required class="w-full p-2 border border-stone-300 rounded-md" autocomplete="email">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="message">Message</label>
              <textarea id="message" v-model="contactForm.message" required class="w-full p-2 border border-stone-300 rounded-md h-32"></textarea>
            </div>
            <UButton type="submit" size="lg" color="teal">Send Message</UButton>
            <p v-if="formStatus === 'success'" class="text-(--brand) font-medium">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center border-t border-stone-100 text-stone-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-stone-100 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center" color="teal">Call</UButton>
      <UButton :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`" class="flex-1 justify-center" variant="outline" color="teal">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
