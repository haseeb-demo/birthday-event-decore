<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "birthday event decore",
  category: "Event planner",
  address: "grant Street 60, F-6/3 F 6/3 F-6, Islamabad, 44000, Pakistan",
  latitude: 33.7320613,
  longitude: 73.0827394,
  phone: "+92 301 9510230",
  rating: 5,
  review_count: 7,
  reviews_per_rating: { "5": 7 },
  reviews: [
    { name: "Mubeen ishfaq", rating: 5, date: "2026-09-10", text: "Really loved our experience here! The birthday setup was beautiful and exactly what we were hoping for. The balloons, flowers, and decoration looked amazing, and the whole place had such a nice atmosphere. The staff were also very cooperative and helpful. We had a great time and our guests really enjoyed it too. Would definitely recommend this place for birthdays and special occasions!", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjWuRQYA84RrCIb1xZ5KlTV-v4a95O6sDLbCkL8K1CKeU80VqV_zYw=s120-c-rp-mo-br100" },
    { name: "Huma Khan", rating: 5, date: "2026-08-14", text: "This is my 2nd time with them and I have never been disappointed. Professional, efficient, and highly cooperative. They always deliver whatever theme I require. I can not recommend them enough!", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjW6OB3YuOe-I9CZVqWM2JZZJOjsdakIM5JeGHNG0K4WeGR7hEEf=s120-c-rp-mo-ba12-br100" },
    { name: "Faheem Khan", rating: 5, date: "2026-08-31", text: "I had a wonderful experience with their birthday balloon decoration service in F-7. The decoration was elegant, well-organized, and exactly as I expected. The team was professional, punctual, and paid attention to all the little details. Everything looked beautiful and made the birthday celebration even more special. Highly recommended for anyone looking for a reliable and decent decoration service in Islamabad.", avatar: "https://lh3.googleusercontent.com/a/ACg8ocJPl0ZsZW2Z2x5gvPOEvWBp0lMJ0Xk8SiDH4pbJrk8HMbxoZg=s120-c-rp-mo-br100" },
    { name: "M. Nazam", rating: 5, date: "2026-08-30", text: "I had a balloon decoration done for a birthday in F-6, Islamabad, and I was really impressed with the service. The decoration was beautiful, elegant, and perfectly arranged. The team was professional, cooperative, and arrived on time. Everything lookedy amazing and made the birthday celebration even more special. Highly recommended for anyone looking for quality balloon decoration in Islamabad! 🎈🎉", avatar: "https://lh3.googleusercontent.com/a/ACg8ocJtprs5ZNf2JN35fUqEeKq1qFT73v1SWry90qi_A6jT0Cj-3w=s120-c-rp-mo-br100" },
    { name: "Syed Hamza Gillani", rating: 5, date: "2026-08-24", text: "Today evening flower bouquet provide in f7 at my home. I recommend this the flower home hop", avatar: "https://lh3.googleusercontent.com/a/ACg8ocK6-YYIeo2GYgAaEapPLWLXrUceq8oTkgM3btPG2LZCHJra9g=s120-c-rp-mo-br100" }
  ],
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcC7ES_yl2QYwDaqp_YmWBCnIB77pCOYa2ggoDRfh277fu5_j-_s5N6X9pBzsRlAhfbt_4J3CxPV2fDOAZvuMQpkoaW9MkcH-3tYHNvrgQ-L9Wq4uF2mVRJslApJFN9ZOwZ_WehH0okB7Ri=w1200-k-no"
}

const theme = {
  brand: '#e11d48',
  brandDark: '#be123c',
  brandSoft: '#fff1f2',
  brandInk: '#9f1239'
}

useSeoMeta({
  title: `${business.title} | Event planner in Islamabad`,
  description: `Birthday event decore provides professional balloon decoration, flower bouquets, and event planning services in F-6, Islamabad. Highly rated for creativity and reliability.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: { addressCountry: 'PK', addressLocality: 'Islamabad', streetAddress: business.address },
    telephone: business.phone,
    geo: { latitude: business.latitude, longitude: business.longitude }
  })
])

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 scroll-smooth" :style="`--brand:${theme.brand};--brand-dark:${theme.brandDark};--brand-soft:${theme.brandSoft};--brand-ink:${theme.brandInk}`">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-(--brand) text-white">Skip to content</a>
        <span class="font-bold text-xl">{{ business.title }}</span>
        <div class="hidden md:flex items-center gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="px-5 py-2.5 rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 p-6 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <section class="relative bg-(--brand-soft) py-24 px-6">
        <div class="max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-6">
            <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight text-stone-950">Professional Event Decoration in Islamabad</h1>
            <p class="text-xl text-stone-700">Expert balloon styling, elegant floral arrangements, and personalized event planning for birthdays and special occasions.</p>
            <div class="flex flex-wrap gap-4 pt-4">
              <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="px-8 py-4 rounded-full bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors text-center">Call for Booking</a>
            </div>
            <div class="flex items-center gap-2">
              <div class="flex text-(--brand)">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" />
              </div>
              <span class="font-medium text-stone-900">{{ business.rating }} · {{ business.review_count }} reviews</span>
            </div>
          </div>
          <img :src="business.thumbnail" :alt="`${business.title} – ${business.category}`" class="rounded-2xl shadow-xl w-full aspect-[4/3] object-cover" fetchpriority="high" loading="eager" @error.once="$event.target.style.display='none'">
        </div>
      </section>

      <section id="about" class="py-24 px-6 max-w-7xl mx-auto scroll-mt-24">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-6">
            <h2 class="text-3xl font-bold text-stone-950">Why choose our services?</h2>
            <p class="text-lg text-stone-700 leading-relaxed">Whether you are planning a small intimate party or a grand celebration, our team ensures that every detail is handled with professionalism and care. We specialize in transforming spaces into vibrant, memorable environments through elegant balloon styling and fresh floral designs.</p>
            <ul class="grid gap-4">
              <li class="flex items-start gap-3"><UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" /> Professional and punctual delivery</li>
              <li class="flex items-start gap-3"><UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" /> Custom themes tailored to your vision</li>
              <li class="flex items-start gap-3"><UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" /> Highly cooperative and responsive team</li>
            </ul>
          </div>
          <div class="bg-stone-100 rounded-2xl aspect-square flex items-center justify-center border border-stone-200">
            <UIcon name="i-lucide-party-popper" class="size-24 text-stone-300" />
          </div>
        </div>
      </section>

      <section id="reviews" class="py-24 px-6 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(review, i) in business.reviews.slice(0, 6)" :key="i" class="bg-white p-8 rounded-2xl border border-stone-100 shadow-sm flex flex-col gap-4">
              <div class="flex items-center gap-4">
                <UAvatar :src="review.avatar" :alt="review.name" size="lg" />
                <div>
                  <div class="font-bold text-stone-900">{{ review.name }}</div>
                  <div class="text-sm text-stone-500">{{ new Date(review.date).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}</div>
                </div>
              </div>
              <p class="text-stone-700 leading-relaxed flex-grow whitespace-pre-line text-sm">{{ review.text }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 px-6 max-w-7xl mx-auto scroll-mt-24">
        <div class="grid md:grid-cols-2 gap-12 bg-white rounded-3xl border border-stone-100 shadow-sm p-8">
          <div class="space-y-8">
            <h2 class="text-3xl font-bold">Visit us</h2>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
              <div>
                <p class="font-semibold">Address</p>
                <p class="text-stone-600">{{ business.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
              <div>
                <p class="font-semibold">Phone</p>
                <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
              </div>
            </div>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="inline-block px-8 py-4 rounded-full bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors">Get Directions</a>
          </div>
          <div class="h-80 md:h-full rounded-2xl overflow-hidden border border-stone-200">
            <iframe 
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" 
              width="100%" height="100%" loading="lazy" :title="`Map showing ${business.title}`" 
              referrerpolicy="no-referrer-when-downgrade" class="border-none" />
          </div>
        </div>
      </section>
    </main>

    <footer class="py-12 px-6 border-t border-stone-200 mt-12">
      <div class="max-w-7xl mx-auto text-center text-stone-500 text-sm">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
