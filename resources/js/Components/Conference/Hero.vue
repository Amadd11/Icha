<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';

const props = defineProps({
    conference: {
        type: Object,
        default: null,
    },
    countdown: {
        type: Object,
        required: true,
    },
    countdownUnits: {
        type: Array,
        default: () => [],
    },
});

function formatHeroUrl(path) {
    if (!path) return '';
    if (path.startsWith('http://') || path.startsWith('https://')) return path;
    if (path.startsWith('/storage/')) return path;
    if (path.startsWith('storage/')) return '/' + path;
    if (path.startsWith('/assets/')) return path;
    return '/storage/' + path;
}

const carouselImages = computed(() => {
    // 1. Check array of hero_images uploaded by admin
    if (Array.isArray(props.conference?.hero_images) && props.conference.hero_images.length > 0) {
        const list = props.conference.hero_images.map(img => formatHeroUrl(img)).filter(Boolean);
        if (list.length > 0) return list;
    }

    // 2. Default fallback: UMSURA Campus Photo
    return ['/assets/images/umsura.png'];
});

const currentIndex = ref(0);
let intervalId = null;

function startAutoSlide() {
    if (intervalId) clearInterval(intervalId);
    if (carouselImages.value.length > 1) {
        intervalId = setInterval(() => {
            currentIndex.value = (currentIndex.value + 1) % carouselImages.value.length;
        }, 5000);
    }
}

function setSlide(idx) {
    currentIndex.value = idx;
    startAutoSlide();
}

onMounted(() => {
    startAutoSlide();
});

onUnmounted(() => {
    if (intervalId) clearInterval(intervalId);
});

const locationText = computed(() => {
    const conf = props.conference;
    if (!conf) return 'UMSURA, Surabaya';
    if (conf.venue && conf.city) {
        if (conf.venue.toLowerCase().includes(conf.city.toLowerCase())) {
            return conf.venue;
        }
        return `${conf.venue}, ${conf.city}`;
    }
    return conf.venue || conf.city || 'UMSURA, Surabaya';
});

function formatDateRange(startDateStr, endDateStr, defaultFallback) {
    if (!startDateStr) return defaultFallback;
    try {
        const start = new Date(startDateStr);
        if (isNaN(start.getTime())) return defaultFallback;

        const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
        const startDay = start.getDate();
        const startMonth = months[start.getMonth()];
        const startYear = start.getFullYear();

        if (!endDateStr) {
            return `${startDay} ${startMonth} ${startYear}`;
        }

        const end = new Date(endDateStr);
        if (isNaN(end.getTime())) {
            return `${startDay} ${startMonth} ${startYear}`;
        }

        const endDay = end.getDate();
        const endMonth = months[end.getMonth()];
        const endYear = end.getFullYear();

        if (startYear === endYear) {
            if (startMonth === endMonth) {
                if (startDay === endDay) {
                    return `${startDay} ${startMonth} ${startYear}`;
                }
                return `${startDay}–${endDay} ${startMonth} ${startYear}`;
            }
            return `${startDay} ${startMonth} – ${endDay} ${endMonth} ${startYear}`;
        }
        return `${startDay} ${startMonth} ${startYear} – ${endDay} ${endMonth} ${endYear}`;
    } catch {
        return defaultFallback;
    }
}

const formattedConferenceDates = computed(() => {
    return formatDateRange(props.conference?.start_date, props.conference?.end_date, '10–11 Nov 2026');
});

const abstractSchedule = computed(() => {
    const conf = props.conference;
    // 1. Read structured milestone dates
    if (conf?.abstract_open_date || conf?.abstract_deadline) {
        return {
            title: 'Abstract Open',
            period: formatDateRange(conf.abstract_open_date, conf.abstract_deadline, '11 Aug – 3 Oct'),
        };
    }

    // 2. Fallback to timeline if ever defined
    const match = conf?.timelines?.find(t => /abstract/i.test(t.title || ''));
    if (match?.period) {
        return {
            title: 'Abstract Open',
            period: match.period,
        };
    }

    return {
        title: 'Abstract Open',
        period: '11 Aug – 3 Oct',
    };
});
</script>

<template>
    <section id="hero" class="relative flex min-h-screen flex-col lg:flex-row bg-[#1a1133] overflow-hidden pt-12 lg:pt-16 pb-12 border-b border-purple-900/30">
        
        <!-- Clean Layered Gradient Background -->
        <div class="absolute inset-0 bg-gradient-to-b from-[#160c2d] via-[#241747] to-[#160c2d] pointer-events-none"></div>

        <!-- Enhanced Distinct Micro-Dot Matrix Pattern -->
        <div 
            class="absolute inset-0 pointer-events-none opacity-45"
            style="background-image: radial-gradient(rgba(255, 255, 255, 0.45) 1.5px, transparent 1.5px); background-size: 24px 24px; mask-image: radial-gradient(ellipse 85% 75% at 50% 40%, #000 40%, transparent 95%); -webkit-mask-image: radial-gradient(ellipse 85% 75% at 50% 40%, #000 40%, transparent 95%);"
        ></div>

        <!-- Refined Soft Atmospheric Lightings -->
        <div class="pointer-events-none absolute -top-24 left-1/2 -translate-x-1/2 h-[350px] w-[700px] rounded-full bg-purple-500/15 blur-[100px]"></div>
        <div class="pointer-events-none absolute top-1/3 left-10 h-[300px] w-[300px] rounded-full bg-amber-400/10 blur-[90px]"></div>
        <div class="pointer-events-none absolute bottom-10 right-10 h-[350px] w-[350px] rounded-full bg-indigo-500/10 blur-[100px]"></div>

        <!-- Left Column (Content) with Staggered Fade-in Animation -->
        <div class="relative z-10 flex w-full lg:w-1/2 flex-col justify-center px-6 py-6 md:px-12 lg:px-16 xl:px-24">
            
            <!-- Badge & Subtitle (Fade In 1) -->
            <div class="mb-4 flex flex-col items-start gap-2 animate-fade-in-up delay-100 opacity-0">
                <p class="text-xs md:text-sm font-bold uppercase tracking-[0.2em] text-gold">
                    {{ conference?.title ? '' : 'International Conference on Healthcare Administration' }}
                </p>
            </div>

            <!-- Main Title (Fade In 2) -->
            <h1 class="mb-4 font-sans text-5xl font-extrabold leading-[1.1] tracking-tight md:text-6xl lg:text-7xl drop-shadow-xs animate-fade-in-up delay-200 opacity-0">
                <span class="text-gold">
                    {{ conference?.title || 'ICHA 2026' }}
                </span>
            </h1>

            <!-- Description (Fade In 3) -->
            <p class="mb-6 text-base md:text-lg leading-relaxed text-purple-100/90 max-w-xl font-medium animate-fade-in-up delay-300 opacity-0">
                <strong class="font-bold text-white">{{ conference?.tagline || 'Musyawarah Nasional PIPMARSI' }}</strong><br />
                <em class="not-italic opacity-90">{{ conference?.theme || 'Leading the Future of Healthcare Administration' }}</em>
            </p>

            <!-- Call To Actions (Fade In 4) -->
            <div class="mb-8 flex flex-wrap items-center gap-4 animate-fade-in-up delay-450 opacity-0">
                <a
                    href="#abstract"
                    class="btn-shimmer group relative inline-flex items-center justify-center gap-2 overflow-hidden rounded-2xl bg-gold hover:bg-amber-400 px-7 py-3.5 text-sm font-bold text-slate-950 shadow-md shadow-amber-500/15 transition-all hover:scale-103 cursor-pointer"
                >
                    <span class="relative z-10">Submit Your Abstract</span>
                    <svg class="relative z-10 h-4 w-4 transition-transform group-hover:translate-x-1" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                    </svg>
                </a>
                <a
                    href="#about"
                    class="inline-flex items-center justify-center rounded-2xl border border-white/20 bg-white/10 px-7 py-3.5 text-sm font-bold text-white transition-all hover:bg-white/20 hover:border-white/40 cursor-pointer"
                >
                    Learn More
                </a>
            </div>

            <!-- Info & Countdown Grid (Fade In 5) -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 border-y border-purple-800/50 py-5 mb-6 animate-fade-in-up delay-600 opacity-0">
                <!-- Quick Info -->
                <div class="flex flex-col gap-4">
                    <div class="flex items-center gap-3">
                        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-purple-800/40 text-purple-200 border border-purple-500/30 shrink-0">
                            <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                            </svg>
                        </div>
                        <div>
                            <strong class="block text-sm font-bold text-white leading-tight line-clamp-1 max-w-[220px]" :title="locationText">{{ locationText }}</strong>
                            <span class="text-xs font-semibold text-purple-300">{{ formattedConferenceDates }}</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gold/20 text-gold border border-gold/30 shrink-0">
                            <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                            </svg>
                        </div>
                        <div>
                            <strong class="block text-sm font-bold text-white leading-tight line-clamp-1 max-w-[200px]" :title="abstractSchedule.title">{{ abstractSchedule.title }}</strong>
                            <span class="text-xs font-semibold text-gold">{{ abstractSchedule.period }}</span>
                        </div>
                    </div>
                </div>

                <!-- Countdown -->
                <div class="flex flex-col justify-center sm:border-l border-t sm:border-t-0 border-purple-800/50 pt-4 sm:pt-0 sm:pl-6">
                    <span class="text-[10px] font-bold uppercase tracking-wider text-purple-300 mb-1.5">Time Remaining</span>
                    <div class="flex gap-4">
                        <div v-for="unit in countdownUnits" :key="unit.key" class="flex flex-col items-center">
                            <span class="text-2xl font-black tabular-nums tracking-tight text-white drop-shadow-md">{{ countdown[unit.key] }}</span>
                            <span class="text-[0.6rem] font-bold uppercase tracking-widest text-purple-400">{{ unit.label }}</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Hosted By (Fade In 6) -->
            <div class="flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-6 mt-2 animate-fade-in-up delay-750 opacity-0">
                <span class="text-xs font-bold uppercase tracking-[0.2em] text-purple-300/80 shrink-0">Hosted by</span>
                <div class="flex flex-wrap items-center gap-5 sm:gap-6">
                    <img src="/assets/logo/logo-pipmarsi.png" alt="PIPMARSI" class="h-10 md:h-12 lg:h-14 w-auto object-contain drop-shadow-md transition-transform hover:scale-105" />
                    <img src="/assets/logo/logo-umsura.png" alt="UMSURA" class="h-10 md:h-12 lg:h-14 w-auto object-contain drop-shadow-md transition-transform hover:scale-105" />
                    <img src="/assets/logo/logo-ub.png" alt="Universitas Brawijaya" class="h-10 md:h-12 lg:h-14 w-auto object-contain drop-shadow-md transition-transform hover:scale-105" />
                    <img src="/assets/logo/logo-umy.png" alt="Universitas Muhammadiyah Yogyakarta" class="h-10 md:h-12 lg:h-14 w-auto object-contain drop-shadow-md transition-transform hover:scale-105" />
                </div>
            </div>

        </div>

        <!-- Right Column (Image Carousel) with Fade In Right Animation -->
        <div class="relative w-full lg:w-1/2 p-6 md:p-8 lg:p-10 flex items-center justify-center animate-fade-in-right delay-200 opacity-0">
            
            <!-- Modern Large Rounded Carousel Container -->
            <div class="relative w-full max-w-xl lg:max-w-2xl xl:max-w-3xl h-[380px] sm:h-[460px] md:h-[540px] lg:h-[600px] xl:h-[650px] overflow-hidden rounded-[2.5rem] md:rounded-[3rem] shadow-2xl border border-purple-500/30 bg-slate-900">
                
                <!-- Images Loop -->
                <transition-group name="carousel-fade" tag="div" class="absolute inset-0">
                    <div 
                        v-for="(img, idx) in carouselImages" 
                        :key="img" 
                        v-show="currentIndex === idx"
                        class="absolute inset-0 w-full h-full"
                    >
                        <img :src="img" alt="Hero Image" class="w-full h-full object-cover object-center scale-105 animate-slow-pan" />
                        
                    </div>
                </transition-group>

                <!-- Carousel Indicators -->
                <div v-if="carouselImages.length > 1" class="absolute top-6 right-6 z-20 flex gap-2">
                    <button 
                        v-for="(_, idx) in carouselImages" 
                        :key="idx" 
                        @click="setSlide(idx)"
                        class="h-2 rounded-full transition-all duration-300 cursor-pointer shadow-sm"
                        :class="currentIndex === idx ? 'w-8 bg-amber-400 shadow-amber-400/50' : 'w-3 bg-white/40 hover:bg-white/70'"
                        :aria-label="'Switch to slide ' + (idx + 1)"
                    ></button>
                </div>
            </div>
        </div>

    </section>
</template>

<style scoped>
/* Staggered Smooth Fade In Up Animations */
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(22px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes fadeInRight {
    from {
        opacity: 0;
        transform: translateX(25px) scale(0.98);
    }
    to {
        opacity: 1;
        transform: translateX(0) scale(1);
    }
}

.animate-fade-in-up {
    animation: fadeInUp 0.85s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.animate-fade-in-right {
    animation: fadeInRight 0.95s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

/* Staggered Timing Delays */
.delay-100 { animation-delay: 100ms; }
.delay-200 { animation-delay: 200ms; }
.delay-300 { animation-delay: 320ms; }
.delay-450 { animation-delay: 460ms; }
.delay-600 { animation-delay: 600ms; }
.delay-750 { animation-delay: 750ms; }

/* Smooth fade for carousel images */
.carousel-fade-enter-active,
.carousel-fade-leave-active {
    transition: opacity 1.5s ease-in-out;
}
.carousel-fade-enter-from,
.carousel-fade-leave-to {
    opacity: 0;
}
.carousel-fade-enter-to,
.carousel-fade-leave-from {
    opacity: 1;
}

/* Very slow pan animation for the background image inside the carousel to make it dynamic */
@keyframes slow-pan {
    0% { transform: scale(1.05) translate(0, 0); }
    50% { transform: scale(1.1) translate(-1%, -1%); }
    100% { transform: scale(1.05) translate(0, 0); }
}
.animate-slow-pan {
    animation: slow-pan 20s ease-in-out infinite;
}
</style>
