<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "1Event",
  category: "Wedding planner",
  phone: "+92 316 0532387",
  address: "Al Haseeb food, Sabroso Food Nawaz, Islamabad Expy, Burma Town, Islamabad, 51000, Pakistan",
  lat: 33.6443145,
  lng: 73.1121508,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcRYenP8P-a7MWl-mNHpSbnuaTzgqRrKBAuQSfMNgSyzjt32-jF8ifjDkhav2ARUFDRw5_CZvS23uB-NH9Tv5wz7mXNUhE30MlPPUGSYVrQfw03BORYRpQo1rr-CAtTxibA_l-aoQ=w1200-k-no",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  }
}

const theme = {
  brand: "#e11d48",
  brandDark: "#be123c",
  brandSoft: "#fff1f2",
  brandInk: "#9f1239"
}

const isMenuOpen = ref(false)

const sections = [
  { id: 'about', label: 'About' },
  { id: 'visit', label: 'Visit Us' },
  { id: 'contact', label: 'Contact' }
]

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `${business.title} is a professional wedding planner based in Burma Town, Islamabad. Contact us for your special day.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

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
</script>

<template>
  <div class="min-h-screen bg-white text-zinc-900" :style="{ '--brand': theme.brand, '--brand-dark': theme.brandDark, '--brand-soft': theme.brandSoft, '--brand-ink': theme.brandInk }">
    <header class="sticky top-0 z-50 border-b border-zinc-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold tracking-tight">{{ business.title }}</div>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink)">{{ s.label }}</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white transition hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
        </div>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-zinc-200 bg-white p-4 space-y-4">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="block text-base font-medium" @click="isMenuOpen = false">{{ s.label }}</a>
        <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="block rounded-lg bg-(--brand) px-4 py-3 text-center font-semibold text-white">Call Now</a>
      </div>
    </header>

    <main id="skip">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
          <div>
            <h1 class="text-5xl font-extrabold tracking-tighter sm:text-6xl">{{ business.title }}</h1>
            <p class="mt-6 text-xl text-zinc-600 max-w-lg">Professional wedding planning services in Islamabad. Let us help you organize your special day with care and expertise.</p>
            <div class="mt-10 flex flex-wrap gap-4">
              <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="rounded-full bg-(--brand) px-8 py-3.5 font-semibold text-white transition hover:bg-(--brand-dark) motion-reduce:transition-none">Call to Plan</a>
              <a href="#visit" class="rounded-full border border-zinc-300 px-8 py-3.5 font-semibold text-zinc-900 transition hover:bg-zinc-50">Get Directions</a>
            </div>
          </div>
          <img :src="business.thumbnail" :alt="`${business.title} – ${business.category}`" width="600" height="400" class="rounded-2xl shadow-xl w-full aspect-video object-cover" loading="eager" fetchpriority="high" @error="$event.target.style.display = 'none'" />
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h2 class="text-3xl font-bold tracking-tight">About Our Service</h2>
          <p class="mt-6 text-lg text-zinc-700 leading-relaxed">
            As your dedicated wedding planner in Islamabad, we focus on bringing your vision to life. From initial coordination to the final moments, we are here to ensure your event runs smoothly.
          </p>
        </div>
      </section>

      <section id="visit" class="mx-auto max-w-7xl px-4 py-20 scroll-mt-24">
        <h2 class="text-3xl font-bold tracking-tight">Visit Us</h2>
        <div class="mt-12 grid gap-12 lg:grid-cols-2">
          <div>
            <address class="not-italic text-lg text-zinc-700 space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ business.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ business.phone }}</p>
            </address>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.lat},${business.lng}`" target="_blank" rel="noopener noreferrer" class="mt-8 inline-flex items-center gap-2 font-semibold text-(--brand-ink) hover:underline">
              Get Directions <UIcon name="i-lucide-arrow-right" />
            </a>
          </div>
          <div class="aspect-video w-full rounded-2xl overflow-hidden shadow-inner">
            <iframe 
              :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" 
              width="100%" height="100%" loading="lazy" 
              :title="`Map showing ${business.title}`"
              referrerpolicy="no-referrer-when-downgrade"
              class="border-0"
            />
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-zinc-200 bg-zinc-50 py-12">
      <div class="mx-auto max-w-7xl px-4 text-center">
        <p class="font-bold text-zinc-900">{{ business.title }}</p>
        <p class="mt-2 text-sm text-zinc-500">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
