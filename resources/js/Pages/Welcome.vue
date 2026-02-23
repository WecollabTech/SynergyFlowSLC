<script setup>
import { ref } from "vue";
import { Head } from "@inertiajs/vue3";
import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";
import { Navigation, Pagination, Autoplay } from "swiper/modules";
import Swal from "sweetalert2";

import Header from "@/Vistas/Header.vue";
import Footer from "@/Vistas/Footer.vue";

// Simulación de autenticación
const isLoggedIn = ref(false);

// Click en tarjetas
const handleCardClick = (tutorial) => {
    if (isLoggedIn.value) {
        window.location.href = tutorial.link;
    } else {
        Swal.fire({
            title: "Iniciar sesión requerido",
            text: "Debes iniciar sesión para ver este contenido.",
            icon: "warning",
            showCancelButton: true,
            confirmButtonText: "Iniciar sesión",
            cancelButtonText: "Cancelar",
        }).then((result) => {
            if (result.isConfirmed) {
                window.location.href = "/login";
            }
        });
    }
};

// Tutoriales
const tutoriales = [
    {
        titulo: "Tutorial de Vue.js",
        descripcion: "Aprende los fundamentos de Vue.js",
        imagen: "https://escuelafullstack.com/web/image/slide.channel/22/image_512",
        link: "https://vuejs.org",
    },
    {
        titulo: "Tutorial de React",
        descripcion: "Construye aplicaciones con React",
        imagen: "https://assets-global.website-files.com/5b6901669b93d7837e36dc4c/615e177cd027d456769dd210_React-Native-1.png",
        link: "https://react.dev",
    },
    {
        titulo: "Tutorial de CRM",
        descripcion: "Ventas de CRM",
        imagen: "https://th.bing.com/th/id/OIP.XCyLZC0FEtD2UE1Qr_UHhgHaE8",
        link: "https://react.dev",
    },
];

// Imágenes del slider
const imagenes = [
    "https://assets.turismocity.com/hotelImages/1678977396639_000.jpg",
    "https://assets.turismocity.com/hotelImages/1678977396639_000.jpg",
    "https://assets.turismocity.com/hotelImages/1678977396639_000.jpg",
];

// Autoplay principal
const autoplayDelay = ref(30000);
</script>

<template>
    <Head title="Home" />

    <div>
        <Header
            :isLoginPage="true"
            :canLogin="true"
            :canRegister="true"
            :showHeaderBottom="true"
        />

        <!-- HERO / SLIDER -->
        <main class="relative w-full h-[50vh] sm:h-[60vh] md:h-[70vh]">
            <Swiper
                :modules="[Navigation, Pagination, Autoplay]"
                :slidesPerView="1"
                :navigation="true"
                :pagination="{ clickable: true }"
                :autoplay="{
                    delay: autoplayDelay,
                    disableOnInteraction: false,
                }"
                class="w-full h-full"
            >
                <!-- Slide video -->
                <SwiperSlide>
                    <div class="relative w-full h-full">
                        <div class="video-container">
                            <video
                                autoplay
                                muted
                                loop
                                playsinline
                                class="video"
                            >
                                <source
                                    src="/video/Bienvenidos.mp4"
                                    type="video/mp4"
                                />
                                Tu navegador no soporta el video.
                            </video>
                        </div>

                        <div class="absolute inset-0 bg-black/50"></div>

                        <div
                            class="absolute inset-0 z-10 flex flex-col items-center justify-center text-center text-white px-4"
                        >
                            <h1 class="text-2xl sm:text-4xl font-extrabold">
                                BIENVENIDOS A WE COLLAB
                            </h1>
                            <p class="mt-4 text-sm sm:text-lg">
                                Descubre los mejores tutoriales en línea
                            </p>
                        </div>
                    </div>
                </SwiperSlide>

                <!-- Slides imágenes -->
                <SwiperSlide v-for="(imagen, index) in imagenes" :key="index">
                    <div
                        class="relative w-full h-full bg-cover bg-center flex items-center justify-center"
                        :style="{ backgroundImage: `url(${imagen})` }"
                    >
                        <div class="absolute inset-0 bg-black/50"></div>

                        <div
                            class="relative z-10 text-center text-white max-w-2xl"
                        >
                            <h1 class="text-2xl sm:text-4xl font-extrabold">
                                BIENVENIDOS A WE COLLAB
                            </h1>
                            <p class="mt-4 text-sm sm:text-lg">
                                Descubre los mejores tutoriales en línea
                            </p>
                        </div>
                    </div>
                </SwiperSlide>
            </Swiper>
        </main>

        <!-- VIDEOS DESTACADOS -->
        <section class="mt-12 px-4 sm:px-6 bg-green-100 py-12">
            <h2
                class="text-center text-2xl sm:text-3xl font-bold mb-8 text-gray-900"
            >
                Videos Destacados
            </h2>

            <Swiper
                :modules="[Navigation, Pagination, Autoplay]"
                :spaceBetween="20"
                :slidesPerView="1"
                :breakpoints="{
                    640: { slidesPerView: 2 },
                    1024: { slidesPerView: 3 },
                }"
                :navigation="true"
                :pagination="{ clickable: true }"
                :autoplay="{ delay: 4000, disableOnInteraction: false }"
            >
                <SwiperSlide
                    v-for="(tutorial, index) in tutoriales"
                    :key="index"
                >
                    <div
                        class="bg-white rounded-lg shadow-md hover:scale-105 transition-transform cursor-pointer"
                        @click="handleCardClick(tutorial)"
                    >
                        <img
                            :src="tutorial.imagen"
                            class="w-full h-40 sm:h-48 object-cover"
                        />

                        <div class="p-5">
                            <h3
                                class="text-lg sm:text-xl font-semibold text-gray-800"
                            >
                                {{ tutorial.titulo }}
                            </h3>
                            <p class="mt-2 text-gray-600 text-sm sm:text-base">
                                {{ tutorial.descripcion }}
                            </p>
                        </div>
                    </div>
                </SwiperSlide>
            </Swiper>
        </section>

        <Footer class="mt-6" />
    </div>
</template>

<style scoped>
.video-container {
    width: 100%;
    height: 100%;
    overflow: hidden;
}

.video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    aspect-ratio: 16 / 9;
}
</style>
