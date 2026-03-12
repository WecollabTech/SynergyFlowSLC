<script setup>
import { Head, Link } from "@inertiajs/vue3";
import { ref, onMounted, onUnmounted } from "vue";
import Footer from "@/Components/Footer/Footer.vue";

const props = defineProps({
    canLogin: { type: Boolean },
    canRegister: { type: Boolean },
    laravelVersion: { type: String, required: true },
    phpVersion: { type: String, required: true },
});

const isLoaded = ref(false);
const mobileMenuOpen = ref(false);
const currentSlide = ref(0);
const totalSlides = 5;

// ✅ Popup/Modal control
const showPopup = ref(false);
const popupClosed = ref(false);

// Datos para el carrusel con colores y contenido
const slides = [
    {
        title: "Marketing Digital",
        subtitle: "Estrategias que venden",
        color: "from-blue-600 to-cyan-500",
        image: "https://images.unsplash.com/photo-1460925895917-afdab827c52f?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80",
    },
    {
        title: "Ventas Profesionales",
        subtitle: "Cierra más tratos",
        color: "from-purple-600 to-pink-500",
        image: "https://images.unsplash.com/photo-1556761175-5973dc0f32e7?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80",
    },
    {
        title: "Liderazgo",
        subtitle: "Gestión de equipos",
        color: "from-orange-500 to-red-500",
        image: "https://images.unsplash.com/photo-1519389950473-47ba0277781c?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80",
    },
    {
        title: "Tecnología",
        subtitle: "Innovación constante",
        color: "from-emerald-500 to-teal-500",
        image: "https://images.unsplash.com/photo-1519389950473-47ba0277781c?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80",
    },
    {
        title: "Emprendimiento",
        subtitle: "Crea tu futuro",
        color: "from-indigo-600 to-blue-700",
        image: "https://images.unsplash.com/photo-1556761175-5973dc0f32e7?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80",
    },
];

const navItems = [
    { name: "Inicio", href: "/", icon: "🏠" },
    { name: "Cursos", href: "/courses", icon: "📚" },
    { name: "Marketing", href: "/marketing", icon: "📊" },
    { name: "Ventas", href: "/sales", icon: "💼" },
    { name: "Implementación", href: "/implementation", icon: "🚀" },
    { name: "Soporte", href: "/support", icon: "🎧" },
];

// Cursos populares - Con candado en lugar de precio
const popularCourses = [
    {
        title: "Marketing Digital Avanzado",
        category: "Marketing",
        students: "2.4K estudiantes",
        rating: 4.9,
        locked: true,
        image: "https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
        color: "from-blue-500 to-cyan-400",
    },
    {
        title: "Ventas B2B Estratégicas",
        category: "Ventas",
        students: "1.8K estudiantes",
        rating: 4.8,
        locked: true,
        image: "https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
        color: "from-purple-500 to-pink-400",
    },
    {
        title: "Liderazgo Transformacional",
        category: "Liderazgo",
        students: "3.1K estudiantes",
        rating: 5.0,
        locked: true,
        image: "https://images.unsplash.com/photo-1522071820081-009f0129c71c?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
        color: "from-orange-400 to-red-400",
    },
    {
        title: "Programación Web Full Stack",
        category: "Tecnología",
        students: "4.2K estudiantes",
        rating: 4.9,
        locked: true,
        image: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
        color: "from-emerald-500 to-teal-400",
    },
    {
        title: "Gestión de Proyectos Ágiles",
        category: "Gestión",
        students: "2.8K estudiantes",
        rating: 4.7,
        locked: true,
        image: "https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
        color: "from-indigo-500 to-purple-400",
    },
];

// Beneficios de ser cliente SLC
const benefits = [
    {
        icon: "📚",
        title: "Acceso Ilimitado",
        description:
            "Accede a más de 500 cursos especializados sin restricciones de tiempo ni cantidad",
        color: "from-teal-600 to-teal-800",
        bgColor: "bg-teal-50",
    },
    {
        icon: "🎓",
        title: "Certificaciones Válidas",
        description:
            "Obtén certificados reconocidos internacionalmente al completar cada curso",
        color: "from-blue-500 to-indigo-600",
        bgColor: "bg-blue-50",
    },
    {
        icon: "👨‍🏫",
        title: "Mentoría Personalizada",
        description:
            "Recibe asesoría directa de expertos con años de experiencia en la industria",
        color: "from-purple-500 to-pink-500",
        bgColor: "bg-purple-50",
    },
    {
        icon: "💼",
        title: "Bolsa de Trabajo",
        description: "Accede a ofertas exclusivas de nuestras empresas aliadas",
        color: "from-orange-500 to-red-500",
        bgColor: "bg-orange-50",
    },
    {
        icon: "🔄",
        title: "Actualizaciones Gratis",
        description:
            "Recibe actualizaciones de contenido sin costo adicional de por vida",
        color: "from-green-500 to-emerald-600",
        bgColor: "bg-green-50",
    },
    {
        icon: "🌐",
        title: "Comunidad Global",
        description:
            "Únete a una red de más de 10,000 profesionales y estudiantes",
        color: "from-pink-500 to-rose-600",
        bgColor: "bg-pink-50",
    },
];

// Scroll horizontal para cursos
const coursesContainer = ref(null);
const isDragging = ref(false);
const startX = ref(0);
const scrollLeft = ref(0);

const scrollLeftCarousel = () => {
    if (coursesContainer.value) {
        coursesContainer.value.scrollBy({ left: -320, behavior: "smooth" });
    }
};

const scrollRightCarousel = () => {
    if (coursesContainer.value) {
        coursesContainer.value.scrollBy({ left: 320, behavior: "smooth" });
    }
};

// Drag functionality for mouse
const handleMouseDown = (e) => {
    isDragging.value = true;
    startX.value = e.pageX - coursesContainer.value.offsetLeft;
    scrollLeft.value = coursesContainer.value.scrollLeft;
    coursesContainer.value.style.cursor = "grabbing";
};

const handleMouseLeave = () => {
    isDragging.value = false;
    if (coursesContainer.value) {
        coursesContainer.value.style.cursor = "grab";
    }
};

const handleMouseUp = () => {
    isDragging.value = false;
    if (coursesContainer.value) {
        coursesContainer.value.style.cursor = "grab";
    }
};

const handleMouseMove = (e) => {
    if (!isDragging.value) return;
    e.preventDefault();
    const x = e.pageX - coursesContainer.value.offsetLeft;
    const walk = (x - startX.value) * 2;
    coursesContainer.value.scrollLeft = scrollLeft.value - walk;
};

// ✅ Popup functions
const closePopup = () => {
    showPopup.value = false;
    popupClosed.value = true;
    document.body.style.overflow = "";
};

const openPopup = () => {
    // Check if user already closed it (localStorage)
    const hasClosed = localStorage.getItem("slc_popup_closed");
    if (!hasClosed) {
        // Show popup after 1.5 seconds delay
        setTimeout(() => {
            showPopup.value = true;
            document.body.style.overflow = "hidden"; // Prevent background scroll
        }, 1500);
    }
};

const handleEscapeKey = (e) => {
    if (e.key === "Escape" && showPopup.value) {
        closePopup();
    }
};

let autoplayInterval = null;

const toggleMobileMenu = () => {
    mobileMenuOpen.value = !mobileMenuOpen.value;
    document.body.style.overflow = mobileMenuOpen.value ? "hidden" : "";
};

const closeMobileMenu = () => {
    mobileMenuOpen.value = false;
    document.body.style.overflow = "";
};

const nextSlide = () => {
    currentSlide.value = (currentSlide.value + 1) % totalSlides;
};

const prevSlide = () => {
    currentSlide.value = (currentSlide.value - 1 + totalSlides) % totalSlides;
};

const goToSlide = (index) => {
    currentSlide.value = index;
    resetAutoplay();
};

const startAutoplay = () => {
    autoplayInterval = setInterval(() => {
        nextSlide();
    }, 5000);
};

const resetAutoplay = () => {
    clearInterval(autoplayInterval);
    startAutoplay();
};

onMounted(() => {
    isLoaded.value = true;
    startAutoplay();
    openPopup(); // Show popup on load
    window.addEventListener("keydown", handleEscapeKey);
});

onUnmounted(() => {
    document.body.style.overflow = "";
    clearInterval(autoplayInterval);
    window.removeEventListener("keydown", handleEscapeKey);
});
</script>

<template>
    <Head title="SLC Platform" />

    <!-- ✨ POPUP MODAL PREMIUM SLC MEJORADO -->
    <Transition
        enter-active-class="transition-all duration-500 ease-out"
        enter-from-class="opacity-0 scale-90"
        enter-to-class="opacity-100 scale-100"
        leave-active-class="transition-all duration-300 ease-in"
        leave-from-class="opacity-100 scale-100"
        leave-to-class="opacity-0 scale-90"
    >
        <div
            v-if="showPopup && !popupClosed"
            class="fixed inset-0 z-[100] flex items-start justify-center pt-14 pb-12 px-4"
            @click.self="closePopup"
        >
            <!-- Overlay -->
            <div
                class="absolute inset-0 bg-slate-950/90 backdrop-blur-xl"
            ></div>

            <!-- Efectos decorativos -->
            <div
                class="absolute top-1/4 left-1/4 w-96 h-96 bg-purple-500/30 rounded-full blur-3xl animate-pulse"
            ></div>
            <div
                class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-indigo-500/30 rounded-full blur-3xl animate-pulse delay-1000"
            ></div>

            <!-- Modal -->
            <div
                class="relative bg-white rounded-3xl shadow-2xl max-w-xl w-full overflow-hidden transform transition-all hover:scale-[1.01]"
            >
                <!-- Close -->
                <button
                    @click="closePopup"
                    class="absolute top-4 right-4 w-9 h-9 bg-white/90 hover:bg-white shadow-lg rounded-full flex items-center justify-center transition-all duration-300 hover:scale-110 hover:rotate-90 z-10"
                    aria-label="Cerrar"
                >
                    <svg
                        class="w-4 h-4 text-gray-700"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                    >
                        <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M6 18L18 6M6 6l12 12"
                        />
                    </svg>
                </button>

                <!-- Header -->
                <div
                    class="bg-gradient-to-r from-indigo-600 via-purple-600 to-fuchsia-600 p-8 text-center relative overflow-hidden"
                >
                    <div
                        class="absolute inset-0 opacity-10"
                        style="
                            background-image: radial-gradient(
                                circle at 2px 2px,
                                white 1px,
                                transparent 0
                            );
                            background-size: 30px 30px;
                        "
                    ></div>

                    <span
                        class="inline-block text-xs font-bold bg-white/20 text-white px-3 py-1 rounded-full mb-4 tracking-wider uppercase backdrop-blur-sm border border-white/30"
                    >
                        🎉 Nueva Experiencia
                    </span>

                    <div class="text-5xl mb-4 animate-bounce">🚀</div>

                    <h3
                        class="text-2xl font-black text-white mb-2 drop-shadow-lg"
                    >
                        Bienvenido a SLC
                    </h3>
                    <p class="text-white/90 text-sm font-medium">
                        Impulsa tu crecimiento profesional con aprendizaje
                        inteligente
                    </p>
                </div>

                <!-- Body -->
                <div class="p-6">
                    <!-- Beneficios -->
                    <div class="grid gap-3 mb-6">
                        <div
                            class="flex gap-3 p-4 bg-slate-50 rounded-2xl border border-slate-100"
                        >
                            <div class="text-2xl">📚</div>
                            <div>
                                <p class="font-bold text-gray-900">
                                    +500 Cursos Actualizados
                                </p>
                                <p class="text-xs text-gray-500">
                                    Contenido en constante evolución
                                </p>
                            </div>
                        </div>

                        <div
                            class="flex gap-3 p-4 bg-slate-50 rounded-2xl border border-slate-100"
                        >
                            <div class="text-2xl">🎓</div>
                            <div>
                                <p class="font-bold text-gray-900">
                                    Capacitaciones Oficiales
                                </p>
                                <p class="text-xs text-gray-500">
                                    Reconocimiento profesional internacional
                                </p>
                            </div>
                        </div>

                        <div
                            class="flex gap-3 p-4 bg-slate-50 rounded-2xl border border-slate-100"
                        >
                            <div class="text-2xl">👨‍🏫</div>
                            <div>
                                <p class="font-bold text-gray-900">
                                    Mentoría Especializada
                                </p>
                                <p class="text-xs text-gray-500">
                                    Acompañamiento personalizado 24/7
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- Botones -->
                    <div class="space-y-3">
                        <Link
                            v-if="canRegister"
                            :href="route('register')"
                            @click="closePopup"
                            class="w-full flex items-center justify-center px-6 py-3 bg-gradient-to-r from-indigo-600 via-purple-600 to-fuchsia-600 text-white font-bold rounded-2xl transition-all duration-300 shadow-lg hover:shadow-xl hover:-translate-y-1"
                        >
                            Comenzar Gratis
                        </Link>

                        <Link
                            :href="route('login')"
                            @click="closePopup"
                            class="w-full flex items-center justify-center px-6 py-3 bg-slate-100 hover:bg-slate-200 text-gray-900 font-bold rounded-2xl transition-all duration-300"
                        >
                            Ya tengo cuenta
                        </Link>
                    </div>

                    <!-- Checkbox -->
                    <label class="flex items-center gap-3 mt-6 cursor-pointer">
                        <input
                            type="checkbox"
                            @change="
                                (e) => {
                                    if (e.target.checked) {
                                        localStorage.setItem(
                                            'slc_popup_closed',
                                            'true',
                                        );
                                    }
                                }
                            "
                            class="w-4 h-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500"
                        />
                        <span class="text-xs text-gray-500">
                            No mostrar este mensaje de nuevo
                        </span>
                    </label>
                </div>
            </div>
        </div>
    </Transition>

    <!-- Overlay for mobile menu -->
    <Transition
        enter-active-class="transition-opacity duration-300"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity duration-200"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
    >
        <div
            v-if="mobileMenuOpen"
            class="fixed inset-0 bg-slate-900/90 backdrop-blur-md z-40 lg:hidden"
            @click="closeMobileMenu"
        ></div>
    </Transition>

    <!-- ✨ HEADER FIJO - COLOR ORIGINAL SIEMPRE -->
    <header
        class="fixed top-0 left-0 right-0 z-50 transition-all duration-500 shadow-2xl shadow-black/30"
        :class="
            isLoaded ? 'translate-y-0 opacity-100' : '-translate-y-10 opacity-0'
        "
    >
        <!-- 🔹 NIVEL 1: LOGO + AUTH (Color fijo, sin cambios al scroll) -->
        <div
            class="relative bg-[#200c3e] border-b border-[#200c3e] backdrop-blur-xl"
        >
            <!-- Animated top border -->
            <div
                class="absolute top-0 left-0 right-0 h-0.5 bg-gradient-to-r from-transparent via-indigo-500 to-transparent"
            ></div>

            <div class="max-w-9xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-20">
                    <!-- Logo Section -->
                    <Link href="/" class="flex items-center gap-4 group">
                        <div class="relative">
                            <!-- Glow morado sutil al hover -->
                            <div
                                class="absolute -inset-2 bg-purple-600/30 rounded-2xl blur-xl opacity-0 group-hover:opacity-60 transition-all duration-500"
                            ></div>

                            <!-- Logo real -->
                            <img
                                src="/img/Logo.png"
                                alt="SLC Logo"
                                class="relative h-14 w-auto object-contain transition-all duration-500 group-hover:scale-105"
                            />
                        </div>

                        <!-- Texto -->
                        <div class="flex flex-col">
                            <span
                                class="text-3xl font-black text-white tracking-tight group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r group-hover:from-indigo-300 group-hover:via-purple-300 group-hover:to-indigo-300 transition-all duration-500"
                                >SLC</span
                            >
                            <span
                                class="text-[10px] uppercase tracking-[0.25em] text-purple-300/80 font-semibold hidden sm:block"
                            >
                                Learning Platform
                            </span>
                        </div>
                    </Link>

                    <!-- Desktop Auth Buttons -->
                    <div class="hidden lg:flex items-center gap-3">
                        <template v-if="!$page.props.auth.user">
                            <Link
                                :href="route('login')"
                                class="group relative inline-flex items-center gap-2 px-6 py-2.5 text-sm font-semibold text-white overflow-hidden rounded-xl transition-all duration-300 hover:shadow-xl hover:shadow-indigo-500/25 hover:-translate-y-0.5"
                            >
                                <div
                                    class="absolute inset-0 bg-gradient-to-r from-indigo-600 to-indigo-700 transition-all duration-300 group-hover:from-indigo-700 group-hover:to-indigo-800"
                                ></div>
                                <span class="relative flex items-center gap-2">
                                    <svg
                                        class="w-4 h-4"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                    >
                                        <path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M11 16l-4-4m0 0l4-4m-4 4h14m-5 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h7a3 3 0 013 3v1"
                                        />
                                    </svg>
                                    Iniciar Sesión
                                </span>
                            </Link>
                            <Link
                                v-if="canRegister"
                                :href="route('register')"
                                class="group relative inline-flex items-center gap-2 px-6 py-2.5 text-sm font-semibold text-white overflow-hidden rounded-xl transition-all duration-300 hover:shadow-xl hover:shadow-purple-500/25 hover:-translate-y-0.5"
                            >
                                <div
                                    class="absolute inset-0 bg-gradient-to-r from-purple-600 via-purple-700 to-indigo-700 transition-all duration-300 group-hover:from-purple-700 group-hover:via-indigo-700 group-hover:to-indigo-800"
                                ></div>
                                <span
                                    class="absolute inset-0 bg-white/20 -translate-x-full group-hover:translate-x-full transition-transform duration-700 skew-x-12"
                                ></span>
                                <span class="relative flex items-center gap-2">
                                    <svg
                                        class="w-4 h-4"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                    >
                                        <path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"
                                        />
                                    </svg>
                                    Registrarse
                                </span>
                            </Link>
                        </template>
                        <div
                            v-else
                            class="flex items-center gap-3 pl-4 pr-5 py-2 bg-white/5 hover:bg-white/10 rounded-xl border border-white/10 transition-all duration-300"
                        >
                            <div
                                class="w-9 h-9 rounded-lg bg-gradient-to-br from-purple-500 to-indigo-600 flex items-center justify-center text-white font-bold shadow-lg"
                            >
                                {{
                                    $page.props.auth.user.name
                                        ?.charAt(0)
                                        .toUpperCase() || "U"
                                }}
                            </div>
                            <div class="hidden xl:block">
                                <p class="text-sm font-semibold text-white">
                                    {{
                                        $page.props.auth.user.name?.split(
                                            " ",
                                        )[0]
                                    }}
                                </p>
                                <p
                                    class="text-[10px] text-indigo-300/70 uppercase tracking-wide"
                                >
                                    Admin
                                </p>
                            </div>
                            <Link
                                :href="route('logout')"
                                method="post"
                                class="ml-2 p-1.5 text-gray-400 hover:text-red-400 hover:bg-red-500/10 rounded-lg transition-all"
                            >
                                <svg
                                    class="w-4 h-4"
                                    fill="none"
                                    stroke="currentColor"
                                    viewBox="0 0 24 24"
                                >
                                    <path
                                        stroke-linecap="round"
                                        stroke-linejoin="round"
                                        stroke-width="2"
                                        d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"
                                    />
                                </svg>
                            </Link>
                        </div>
                    </div>

                    <!-- Mobile Menu Button -->
                    <button
                        @click="toggleMobileMenu"
                        class="lg:hidden relative p-3 text-white hover:bg-white/10 rounded-xl transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                        aria-label="Toggle menu"
                    >
                        <div class="w-6 h-5 relative">
                            <span
                                class="absolute left-0 right-0 h-0.5 bg-white rounded-full transition-all duration-300"
                                :class="
                                    mobileMenuOpen ? 'top-2 rotate-45' : 'top-0'
                                "
                            ></span>
                            <span
                                class="absolute left-0 right-0 h-0.5 bg-white rounded-full transition-all duration-200"
                                :class="
                                    mobileMenuOpen
                                        ? 'opacity-0'
                                        : 'top-2 opacity-100'
                                "
                            ></span>
                            <span
                                class="absolute left-0 right-0 h-0.5 bg-white rounded-full transition-all duration-300"
                                :class="
                                    mobileMenuOpen
                                        ? 'top-2 -rotate-45'
                                        : 'top-4'
                                "
                            ></span>
                        </div>
                    </button>
                </div>
            </div>

            <!-- 🔹 NIVEL 2: NAVIGATION (Color fijo también) -->
            <div
                class="hidden lg:block relative bg-[#5B2DA3] backdrop-blur-sm shadow-[0_12px_30px_-12px_rgba(0,0,0,0.45)]"
            >
                <div
                    class="absolute top-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-white/10 to-transparent"
                ></div>

                <div class="max-w-9xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="flex items-center gap-1 h-14">
                        <Link
                            v-for="(item, index) in navItems"
                            :key="index"
                            :href="item.href"
                            class="relative flex items-center gap-2 px-5 py-2.5 text-sm font-semibold text-gray-300 hover:text-white rounded-xl transition-all duration-300 group overflow-hidden"
                        >
                            <span
                                class="absolute inset-0 bg-gradient-to-r from-indigo-600/10 to-purple-600/10 rounded-xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
                            ></span>
                            <span
                                class="absolute bottom-0 left-1/2 -translate-x-1/2 w-0 h-0.5 bg-gradient-to-r from-indigo-500 to-purple-500 rounded-full transition-all duration-300 group-hover:w-3/4"
                            ></span>

                            <span class="relative flex items-center gap-2">
                                <span class="text-lg">{{ item.icon }}</span>
                                {{ item.name }}
                            </span>
                        </Link>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Mobile Menu Panel -->
    <Transition
        enter-active-class="transition-transform duration-300 ease-out"
        enter-from-class="-translate-x-full"
        enter-to-class="translate-x-0"
        leave-active-class="transition-transform duration-200 ease-in"
        leave-from-class="translate-x-0"
        leave-to-class="-translate-x-full"
    >
        <div
            v-if="mobileMenuOpen"
            class="fixed inset-y-0 left-0 w-80 bg-gradient-to-b from-slate-900 via-slate-900 to-indigo-950 z-50 lg:hidden shadow-2xl"
        >
            <div class="flex flex-col h-full">
                <!-- Mobile Menu Header -->
                <div
                    class="flex items-center justify-between p-6 border-b border-white/10"
                >
                    <div class="flex items-center gap-3">
                        <div
                            class="w-10 h-10 bg-gradient-to-br from-indigo-600 to-purple-600 rounded-xl flex items-center justify-center shadow-lg"
                        >
                            <span class="text-white font-bold text-lg">S</span>
                        </div>
                        <div>
                            <p class="text-xl font-bold text-white">SLC</p>
                            <p class="text-xs text-indigo-300/60">Platform</p>
                        </div>
                    </div>
                    <button
                        @click="closeMobileMenu"
                        class="p-2 text-gray-400 hover:text-white hover:bg-white/10 rounded-xl transition-all"
                    >
                        <svg
                            class="w-6 h-6"
                            fill="none"
                            stroke="currentColor"
                            viewBox="0 0 24 24"
                        >
                            <path
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="2"
                                d="M6 18L18 6M6 6l12 12"
                            />
                        </svg>
                    </button>
                </div>
                <!-- Mobile Navigation -->
                <nav class="flex-1 overflow-y-auto p-5 space-y-2">
                    <Link
                        v-for="(item, index) in navItems"
                        :key="index"
                        :href="item.href"
                        @click="closeMobileMenu"
                        class="flex items-center gap-3 px-5 py-4 rounded-xl text-white font-semibold transition-all duration-300 group hover:bg-white/10"
                    >
                        <span class="text-2xl">{{ item.icon }}</span
                        ><span>{{ item.name }}</span>
                    </Link>
                </nav>
                <!-- Mobile Auth Buttons -->
                <div class="p-5 border-t border-white/10 space-y-3">
                    <template v-if="!$page.props.auth.user">
                        <Link
                            :href="route('login')"
                            @click="closeMobileMenu"
                            class="flex items-center justify-center gap-2 w-full px-5 py-3.5 bg-gradient-to-r from-indigo-600 to-indigo-700 hover:from-indigo-700 hover:to-indigo-800 text-white font-semibold rounded-xl transition-all shadow-lg shadow-indigo-500/25"
                            >Iniciar Sesión</Link
                        >
                        <Link
                            v-if="canRegister"
                            :href="route('register')"
                            @click="closeMobileMenu"
                            class="flex items-center justify-center gap-2 w-full px-5 py-3.5 bg-gradient-to-r from-purple-600 via-purple-700 to-indigo-700 hover:from-purple-700 hover:via-indigo-700 hover:to-indigo-800 text-white font-semibold rounded-xl transition-all shadow-lg shadow-purple-500/25"
                            >Registrarse</Link
                        >
                    </template>
                    <div v-else class="space-y-3">
                        <div
                            class="flex items-center gap-3 px-4 py-3 bg-white/5 rounded-xl border border-white/10"
                        >
                            <div
                                class="w-10 h-10 rounded-lg bg-gradient-to-br from-purple-500 to-indigo-600 flex items-center justify-center text-white font-bold"
                            >
                                {{
                                    $page.props.auth.user.name
                                        ?.charAt(0)
                                        .toUpperCase()
                                }}
                            </div>
                            <div class="flex-1 min-w-0">
                                <p
                                    class="text-sm font-semibold text-white truncate"
                                >
                                    {{ $page.props.auth.user.name }}
                                </p>
                                <p class="text-xs text-indigo-300/70 truncate">
                                    {{ $page.props.auth.user.email }}
                                </p>
                            </div>
                        </div>
                        <Link
                            :href="route('logout')"
                            method="post"
                            @click="closeMobileMenu"
                            class="flex items-center justify-center gap-2 w-full px-5 py-3.5 bg-red-500/10 hover:bg-red-500/20 text-red-400 font-semibold rounded-xl transition-all border border-red-500/20"
                            >Cerrar Sesión</Link
                        >
                    </div>
                </div>
            </div>
        </div>
    </Transition>

    <!-- Main Content -->
    <main
        class="relative min-h-screen pt-24 sm:pt-28 lg:pt-32 bg-gradient-to-br from-gray-50 via-white to-gray-100"
    >
        <div class="max-w-9xl mx-auto px-3 sm:px-4 lg:px-8 py-4 sm:py-6">
            <!-- 🎠 HERO CAROUSEL -->
            <div class="relative mb-6 sm:mb-8 lg:mb-12 group">
                <div
                    class="rounded-xl sm:rounded-2xl lg:rounded-3xl h-64 sm:h-72 md:h-80 lg:h-96 w-full shadow-2xl overflow-hidden relative ring-1 ring-black/5"
                >
                    <Transition
                        enter-active-class="transition-all duration-700 ease-out"
                        enter-from-class="opacity-0 scale-105"
                        enter-to-class="opacity-100 scale-100"
                        leave-active-class="transition-all duration-500 ease-in"
                        leave-from-class="opacity-100 scale-100"
                        leave-to-class="opacity-0 scale-95"
                    >
                        <div :key="currentSlide" class="absolute inset-0">
                            <!-- Imagen de fondo con overlay mejorado -->
                            <div class="absolute inset-0">
                                <img
                                    :src="slides[currentSlide].image"
                                    class="w-full h-full object-cover object-center transition-transform duration-700 group-hover:scale-105"
                                    alt="Slide background"
                                    loading="lazy"
                                />
                                <div
                                    class="absolute inset-0 bg-gradient-to-r from-black/70 via-black/40 to-transparent"
                                ></div>
                                <div
                                    class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent"
                                ></div>
                            </div>
                            <!-- Contenido del Slide -->
                            <div
                                class="relative h-full flex items-center px-3 sm:px-4 lg:px-16"
                            >
                                <div
                                    class="max-w-full sm:max-w-lg md:max-w-xl lg:max-w-2xl text-white"
                                >
                                    <div
                                        class="inline-flex items-center gap-1.5 px-2 py-1 sm:px-3 sm:py-1.5 bg-white/10 backdrop-blur-sm rounded-full text-[10px] sm:text-xs font-medium mb-2 sm:mb-3 border border-white/20"
                                    >
                                        <span
                                            class="w-1.5 h-1.5 bg-green-400 rounded-full animate-pulse"
                                        ></span>
                                        <span class="hidden sm:inline"
                                            >Nuevo Curso Disponible</span
                                        ><span class="sm:hidden">Nuevo</span>
                                    </div>
                                    <h2
                                        class="text-lg sm:text-xl md:text-2xl lg:text-4xl xl:text-5xl font-black mb-1 sm:mb-2 lg:mb-4 leading-tight drop-shadow-2xl"
                                    >
                                        {{ slides[currentSlide].title }}
                                    </h2>
                                    <p
                                        class="text-sm sm:text-base lg:text-xl font-bold text-white/95 mb-1 sm:mb-2 lg:mb-3 drop-shadow-lg"
                                    >
                                        {{ slides[currentSlide].subtitle }}
                                    </p>
                                    <p
                                        class="text-xs sm:text-sm lg:text-base text-white/85 mb-3 sm:mb-6 lg:mb-8 leading-relaxed line-clamp-2 sm:line-clamp-none"
                                    >
                                        Domina las habilidades más demandadas
                                        del mercado con nuestros cursos
                                        especializados.
                                    </p>
                                    <div
                                        class="flex items-center gap-2 sm:gap-3"
                                    >
                                        <button
                                            class="px-3 py-2 sm:px-4 sm:py-2.5 lg:px-6 lg:py-3 bg-white text-gray-900 text-[10px] sm:text-xs lg:text-sm font-bold rounded-lg sm:rounded-xl hover:bg-gray-50 transform hover:scale-105 transition-all duration-300 shadow-xl shadow-black/20 flex items-center gap-1 sm:gap-1.5"
                                        >
                                            <span class="hidden sm:inline"
                                                >Ver Curso</span
                                            ><span class="sm:hidden">Ver</span>
                                            <svg
                                                class="w-2.5 h-2.5 sm:w-3 sm:h-3 lg:w-4 lg:h-4"
                                                fill="none"
                                                stroke="currentColor"
                                                viewBox="0 0 24 24"
                                            >
                                                <path
                                                    stroke-linecap="round"
                                                    stroke-linejoin="round"
                                                    stroke-width="2"
                                                    d="M13 7l5 5m0 0l-5 5m5-5H6"
                                                />
                                            </svg>
                                        </button>
                                        <button
                                            class="px-2.5 py-2 sm:px-3 sm:py-2.5 lg:px-5 lg:py-3 bg-white/10 backdrop-blur-sm text-white text-[10px] sm:text-xs lg:text-sm font-semibold rounded-lg sm:rounded-xl hover:bg-white/20 transition-all duration-300 border border-white/30 hidden sm:inline-flex"
                                        >
                                            Info
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </Transition>
                </div>
                <!-- Carousel Navigation Controls -->
                <div
                    class="absolute bottom-0 left-1/2 -translate-x-1/2 translate-y-1/2 sm:translate-y-1/2"
                >
                    <div
                        class="bg-white/95 backdrop-blur-md rounded-full px-3 py-1.5 sm:px-4 sm:py-2 shadow-xl border border-white/50 inline-flex items-center gap-1.5 sm:gap-2 ring-1 ring-black/5"
                    >
                        <button
                            @click="prevSlide"
                            class="p-1 sm:p-1.5 hover:bg-gray-100 rounded-full transition-all duration-300 hover:scale-110 active:scale-95"
                        >
                            <svg
                                class="w-3 h-3 sm:w-3.5 sm:h-3.5 text-gray-700"
                                fill="none"
                                stroke="currentColor"
                                viewBox="0 0 24 24"
                            >
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M15 19l-7-7 7-7"
                                />
                            </svg>
                        </button>
                        <div class="flex items-center gap-1 sm:gap-1.5">
                            <button
                                v-for="i in totalSlides"
                                :key="i"
                                @click="goToSlide(i - 1)"
                                class="w-1.5 h-1.5 sm:w-2 sm:h-2 rounded-full transition-all duration-300"
                                :class="
                                    currentSlide === i - 1
                                        ? 'bg-indigo-600 w-4 sm:w-6'
                                        : 'bg-gray-300 hover:bg-gray-400'
                                "
                            ></button>
                        </div>
                        <button
                            @click="nextSlide"
                            class="p-1 sm:p-1.5 hover:bg-gray-100 rounded-full transition-all duration-300 hover:scale-110 active:scale-95"
                        >
                            <svg
                                class="w-3 h-3 sm:w-3.5 sm:h-3.5 text-gray-700"
                                fill="none"
                                stroke="currentColor"
                                viewBox="0 0 24 24"
                            >
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M9 5l7 7-7 7"
                                />
                            </svg>
                        </button>
                    </div>
                </div>
            </div>

            <!-- 📚 CURSOS POPULARES - CARRUSEL HORIZONTAL -->
            <div class="mb-8 sm:mb-12">
                <div class="text-center mb-6 sm:mb-8">
                    <h2
                        class="text-2xl sm:text-3xl lg:text-4xl font-black text-gray-900 mb-2"
                    >
                        Cursos populares
                    </h2>
                    <p class="text-sm sm:text-base text-gray-600">
                        Contenido exclusivo para miembros SLC
                    </p>
                </div>

                <!-- Carrusel con scroll horizontal -->
                <div class="relative">
                    <!-- Botón izquierdo -->
                    <button
                        @click="scrollLeftCarousel"
                        class="absolute left-0 top-1/2 -translate-y-1/2 z-10 w-10 h-10 sm:w-12 sm:h-12 bg-white rounded-full shadow-lg flex items-center justify-center hover:bg-gray-50 transition-colors -translate-x-1/2"
                    >
                        <svg
                            class="w-5 h-5 sm:w-6 sm:h-6 text-gray-700"
                            fill="none"
                            stroke="currentColor"
                            viewBox="0 0 24 24"
                        >
                            <path
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="2"
                                d="M15 19l-7-7 7-7"
                            />
                        </svg>
                    </button>

                    <!-- Contenedor scrollable -->
                    <div
                        ref="coursesContainer"
                        class="flex gap-4 sm:gap-6 overflow-x-auto scroll-smooth snap-x snap-mandatory px-12 sm:px-16 pb-4"
                        style="
                            scrollbar-width: none;
                            -ms-overflow-style: none;
                            cursor: grab;
                        "
                        @mousedown="handleMouseDown"
                        @mouseleave="handleMouseLeave"
                        @mouseup="handleMouseUp"
                        @mousemove="handleMouseMove"
                    >
                        <div
                            v-for="(course, idx) in popularCourses"
                            :key="idx"
                            class="flex-none w-72 sm:w-80 bg-white rounded-xl sm:rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-300 border border-gray-100 hover:-translate-y-2 group snap-start"
                        >
                            <div class="relative h-44 sm:h-48 overflow-hidden">
                                <img
                                    :src="course.image"
                                    :alt="course.title"
                                    class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                                    loading="lazy"
                                />
                                <div
                                    class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"
                                ></div>
                                <!-- Badge de categoría -->
                                <div class="absolute top-3 left-3">
                                    <span
                                        class="inline-flex items-center px-2.5 py-1 bg-white/90 backdrop-blur-sm rounded-lg text-xs font-semibold text-gray-900"
                                        >{{ course.category }}</span
                                    >
                                </div>
                                <!-- Candado - Material privado -->
                                <div class="absolute top-3 right-3">
                                    <div
                                        class="w-8 h-8 sm:w-10 sm:h-10 bg-white/90 backdrop-blur-sm rounded-full flex items-center justify-center shadow-lg"
                                    >
                                        <svg
                                            class="w-4 h-4 sm:w-5 sm:h-5 text-gray-700"
                                            fill="none"
                                            stroke="currentColor"
                                            viewBox="0 0 24 24"
                                        >
                                            <path
                                                stroke-linecap="round"
                                                stroke-linejoin="round"
                                                stroke-width="2"
                                                d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"
                                            />
                                        </svg>
                                    </div>
                                </div>
                                <!-- Rating y estudiantes -->
                                <div
                                    class="absolute bottom-3 left-3 right-3 flex items-center justify-between text-white text-xs"
                                >
                                    <span class="flex items-center gap-1"
                                        >⭐ {{ course.rating }}</span
                                    >
                                    <span>{{ course.students }}</span>
                                </div>
                            </div>
                            <div class="p-4 sm:p-5">
                                <h3
                                    class="text-sm sm:text-base font-bold text-gray-900 mb-3 line-clamp-2"
                                >
                                    {{ course.title }}
                                </h3>
                                <!-- Badge de contenido exclusivo -->
                                <div class="flex items-center gap-2 mb-3">
                                    <span
                                        class="inline-flex items-center px-2.5 py-1 bg-amber-100 text-amber-800 rounded-lg text-xs font-semibold"
                                    >
                                        <svg
                                            class="w-3 h-3 mr-1"
                                            fill="currentColor"
                                            viewBox="0 0 20 20"
                                        >
                                            <path
                                                fill-rule="evenodd"
                                                d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z"
                                                clip-rule="evenodd"
                                            />
                                        </svg>
                                        Exclusivo
                                    </span>
                                </div>
                                <button
                                    class="w-full px-4 py-2.5 bg-gradient-to-r from-indigo-600 to-purple-600 text-white text-sm font-semibold rounded-lg hover:from-indigo-700 hover:to-purple-700 transition-all duration-300 shadow-lg shadow-indigo-500/30 flex items-center justify-center gap-2"
                                >
                                    <svg
                                        class="w-4 h-4"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                    >
                                        <path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"
                                        />
                                    </svg>
                                    Desbloquear
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Botón derecho -->
                    <button
                        @click="scrollRightCarousel"
                        class="absolute right-0 top-1/2 -translate-y-1/2 z-10 w-10 h-10 sm:w-12 sm:h-12 bg-white rounded-full shadow-lg flex items-center justify-center hover:bg-gray-50 transition-colors translate-x-1/2"
                    >
                        <svg
                            class="w-5 h-5 sm:w-6 sm:h-6 text-gray-700"
                            fill="none"
                            stroke="currentColor"
                            viewBox="0 0 24 24"
                        >
                            <path
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="2"
                                d="M9 5l7 7-7 7"
                            />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- 💎 BENEFICIOS DE SER CLIENTE SLC -->
            <div class="mb-8 sm:mb-12">
                <div class="text-center mb-6 sm:mb-8">
                    <h2
                        class="text-2xl sm:text-3xl lg:text-4xl font-black text-gray-900 mb-2"
                    >
                        Beneficios de ser cliente
                        <span
                            class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 to-purple-600"
                            >SLC</span
                        >
                    </h2>
                    <p class="text-sm sm:text-base text-gray-600">
                        Descubre todo lo que obtienes al unirte a nuestra
                        plataforma
                    </p>
                </div>
                <div
                    class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6"
                >
                    <div
                        v-for="(benefit, idx) in benefits"
                        :key="idx"
                        class="relative overflow-hidden rounded-2xl sm:rounded-3xl p-6 sm:p-8 min-h-[280px] flex flex-col justify-between group cursor-pointer hover:shadow-2xl transition-all duration-300"
                    >
                        <!-- Background gradient -->
                        <div
                            class="absolute inset-0 bg-gradient-to-br transition-all duration-500 group-hover:scale-105"
                            :class="benefit.color"
                        ></div>
                        <!-- Pattern overlay -->
                        <div
                            class="absolute inset-0 opacity-10"
                            style="
                                background-image: radial-gradient(
                                    circle at 2px 2px,
                                    white 1px,
                                    transparent 0
                                );
                                background-size: 30px 30px;
                            "
                        ></div>

                        <!-- Content -->
                        <div class="relative z-10">
                            <div class="text-4xl sm:text-5xl mb-4">
                                {{ benefit.icon }}
                            </div>
                            <h3
                                class="text-xl sm:text-2xl font-bold text-white mb-3"
                            >
                                {{ benefit.title }}
                            </h3>
                            <p
                                class="text-white/90 text-sm sm:text-base leading-relaxed"
                            >
                                {{ benefit.description }}
                            </p>
                        </div>

                        <!-- Decorative element -->
                        <div
                            class="absolute -bottom-10 -right-10 w-32 h-32 bg-white/10 rounded-full blur-2xl group-hover:scale-150 transition-transform duration-500"
                        ></div>
                    </div>
                </div>
            </div>

            <!-- Razones Section -->
            <div
                class="bg-gradient-to-r from-indigo-600 via-purple-600 to-pink-600 rounded-xl sm:rounded-2xl p-4 sm:p-5 lg:p-8 mb-4 sm:mb-6 lg:mb-10 shadow-2xl text-white relative overflow-hidden"
            >
                <div
                    class="absolute inset-0 bg-gradient-to-r from-black/10 via-transparent to-black/10"
                ></div>
                <div class="relative flex items-start gap-3 sm:gap-4">
                    <div
                        class="text-2xl sm:text-3xl lg:text-4xl drop-shadow-lg"
                    >
                        💎
                    </div>
                    <div>
                        <h2
                            class="text-base sm:text-lg lg:text-2xl font-black mb-1 sm:mb-2 drop-shadow"
                        >
                            Razones para usar SLC
                        </h2>
                        <p
                            class="text-white/95 text-xs sm:text-sm lg:text-base leading-relaxed"
                        >
                            Plataforma líder en educación corporativa con más de
                            10,000 estudiantes satisfechos. Cursos actualizados
                            e instructores expertos.
                        </p>
                    </div>
                </div>
            </div>

            <!-- Course Info Section -->
            <div class="text-center mb-6 sm:mb-8 lg:mb-12">
                <div
                    class="inline-flex items-center justify-center w-10 h-10 sm:w-12 sm:h-12 lg:w-14 lg:h-14 bg-gradient-to-br from-indigo-500 to-purple-600 rounded-xl sm:rounded-2xl mb-3 sm:mb-4 shadow-xl shadow-indigo-500/30"
                >
                    <span class="text-lg sm:text-xl lg:text-2xl">📋</span>
                </div>
                <h3
                    class="text-base sm:text-lg lg:text-2xl font-bold text-gray-900 mb-2 sm:mb-3"
                >
                    Información para curso
                </h3>
                <p
                    class="text-xs sm:text-sm lg:text-base text-gray-600 max-w-3xl mx-auto leading-relaxed px-2"
                >
                    Revisa todo lo que necesitas antes de tu registro para
                    evitar complicaciones
                </p>
            </div>

            <!-- Feature Cards -->
            <div
                class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-4 lg:gap-6"
            >
                <div
                    class="bg-white rounded-xl sm:rounded-2xl p-4 sm:p-5 lg:p-6 shadow-lg hover:shadow-2xl transition-all duration-300 border border-gray-100 hover:-translate-y-1 group"
                >
                    <div
                        class="w-10 h-10 sm:w-12 sm:h-12 lg:w-14 lg:h-14 bg-gradient-to-br from-blue-500 to-blue-600 rounded-xl sm:rounded-2xl flex items-center justify-center text-lg sm:text-xl lg:text-2xl mb-3 sm:mb-4 group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-blue-500/30"
                    >
                        📝
                    </div>
                    <h4
                        class="text-sm sm:text-base lg:text-lg font-bold text-gray-900 mb-1.5 sm:mb-2"
                    >
                        Requisitos Previos
                    </h4>
                    <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                        Conocimientos básicos y acceso a internet.
                    </p>
                </div>
                <div
                    class="bg-white rounded-xl sm:rounded-2xl p-4 sm:p-5 lg:p-6 shadow-lg hover:shadow-2xl transition-all duration-300 border border-gray-100 hover:-translate-y-1 group"
                >
                    <div
                        class="w-10 h-10 sm:w-12 sm:h-12 lg:w-14 lg:h-14 bg-gradient-to-br from-purple-500 to-purple-600 rounded-xl sm:rounded-2xl flex items-center justify-center text-lg sm:text-xl lg:text-2xl mb-3 sm:mb-4 group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-purple-500/30"
                    >
                        ⏰
                    </div>
                    <h4
                        class="text-sm sm:text-base lg:text-lg font-bold text-gray-900 mb-1.5 sm:mb-2"
                    >
                        Duración
                    </h4>
                    <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                        Cursos flexibles de 4 a 12 semanas.
                    </p>
                </div>
                <div
                    class="bg-white rounded-xl sm:rounded-2xl p-4 sm:p-5 lg:p-6 shadow-lg hover:shadow-2xl transition-all duration-300 border border-gray-100 hover:-translate-y-1 group"
                >
                    <div
                        class="w-10 h-10 sm:w-12 sm:h-12 lg:w-14 lg:h-14 bg-gradient-to-br from-pink-500 to-pink-600 rounded-xl sm:rounded-2xl flex items-center justify-center text-lg sm:text-xl lg:text-2xl mb-3 sm:mb-4 group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-pink-500/30"
                    >
                        🎓
                    </div>
                    <h4
                        class="text-sm sm:text-base lg:text-lg font-bold text-gray-900 mb-1.5 sm:mb-2"
                    >
                        Certificación
                    </h4>
                    <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                        Diploma reconocido al completar el curso.
                    </p>
                </div>
            </div>
        </div>
    </main>

    <Footer />
</template>

<style scoped>
html {
    scroll-behavior: smooth;
}
.transition-all {
    transition-property: all;
    transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
    transition-duration: 300ms;
}
.line-clamp-2 {
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
/* Ocultar scrollbar pero mantener funcionalidad */
.overflow-x-auto::-webkit-scrollbar {
    display: none;
}
/* Animación de entrada para el popup */
@keyframes bounce-in {
    0% {
        transform: scale(0.9);
        opacity: 0;
    }
    50% {
        transform: scale(1.02);
    }
    100% {
        transform: scale(1);
        opacity: 1;
    }
}
.animate-bounce-in {
    animation: bounce-in 0.4s ease-out forwards;
}
</style>
