<template>
    <div class="modal">
        <div class="bloqueo">
            <h2>Protección contra inspección</h2>

            <!-- Botones para ver video y documento -->
            <div class="botones">
                <button @click="verVideo">Ver Video</button>
                <button @click="verDocumento">Ver Documento</button>
            </div>

            <!-- Contenedor del video (con bloqueo completo) -->
            <div v-if="mostrarVideo" class="bloquear-div">
                <h3>Bloqueo de interacciones en este div</h3>
                <div class="contenedor-videos" @contextmenu.prevent>
                    <div ref="videoContainer"></div>
                    <!-- Contenedor para el video -->
                </div>
            </div>

            <!-- Contenedor del documento (sin bloqueo) -->
            <div v-if="mostrarDocumento" class="contenedor-documento">
                <iframe
                    src="https://docs.google.com/document/d/1RW_HaA-TM1wJJQk3wB5M_FuUvXuV7WJfNX0F0Jlojf0/preview"
                    width="100%"
                    height="600px"
                    style="border: none"
                ></iframe>
            </div>

            <!-- Modal de mensaje después de terminar el video -->
            <div v-if="videoTerminado" class="mensaje-terminado">
                <h3>¡Has terminado el video!</h3>
                <label for="comentario">comentario</label>
                <button @click="cerrarMensaje">Cerrar</button>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            mostrarVideo: false,
            mostrarDocumento: false,
            videoTerminado: false, // Estado para mostrar el mensaje de terminado
            player: null, // Variable para el reproductor de YouTube
        };
    },
    methods: {
        verVideo() {
            this.mostrarVideo = true;
            this.mostrarDocumento = false; // Asegura que solo se muestre uno a la vez
            this.iniciarReproductor();
        },
        verDocumento() {
            this.mostrarDocumento = true;
            this.mostrarVideo = false; // Asegura que solo se muestre uno a la vez
        },
        iniciarReproductor() {
            // Cargar la API de YouTube Iframe Player
            const script = document.createElement("script");
            script.src = "https://www.youtube.com/iframe_api";
            document.body.appendChild(script);

            window.onYouTubeIframeAPIReady = () => {
                this.player = new YT.Player(this.$refs.videoContainer, {
                    height: "315",
                    width: "100%",
                    videoId: "n3SoQi_9u04", // ID del video de YouTube
                    events: {
                        onStateChange: this.onPlayerStateChange,
                    },
                });
            };
        },
        onPlayerStateChange(event) {
            if (event.data === YT.PlayerState.ENDED) {
                this.videoTerminado = true; // Mostrar el modal cuando termine el video
            }
        },
        cerrarMensaje() {
            this.videoTerminado = false; // Cerrar el mensaje
        },
    },
    mounted() {
        // Bloquear clic derecho en toda la página
        window.addEventListener("contextmenu", (event) =>
            event.preventDefault()
        );

        // Bloquear combinaciones de teclas específicas
        window.addEventListener("keydown", (event) => {
            if (
                event.ctrlKey &&
                ["u", "s", "i", "c", "p", "a"].includes(event.key.toLowerCase())
            ) {
                event.preventDefault();
            }

            // Bloquear F12 (DevTools)
            if (event.key === "F12") {
                event.preventDefault();
            }
        });
    },
};
</script>

<style scoped>
/* Estilos generales del modal */
.modal {
    background: #e0e0e0;
    padding: 20px;
    text-align: center;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

/* Contenedor principal de la protección */
.bloqueo {
    background: #f8f5f2;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

/* Contenedor de botones */
.botones {
    margin-bottom: 20px;
}

.botones button {
    background-color: #4caf50;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    margin: 10px;
    cursor: pointer;
}

.botones button:hover {
    background-color: #45a049;
}

/* Contenedor del video */
.bloquear-div {
    margin-top: 15px;
}

.contenedor-videos {
    background: #442c2c;
    color: #fff;
    padding: 15px;
    margin-top: 10px;
    border-radius: 8px;
    user-select: none;
}

/* Contenedor del documento (sin bloqueo) */
.contenedor-documento {
    background: #b23b3b;
    padding: 15px;
    margin-top: 10px;
    border-radius: 8px;
}

/* Estilos para los iframes */
iframe {
    border-radius: 8px;
    margin-top: 10px;
    width: 100%;
    height: auto;
    max-height: 600px;
}

/* Estilos del modal de mensaje */
.mensaje-terminado {
    margin-top: 20px;
    background: #4caf50;
    padding: 20px;
    border-radius: 8px;
    color: white;
}

.mensaje-terminado button {
    background-color: #ff5722;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    margin-top: 10px;
    cursor: pointer;
}

.mensaje-terminado button:hover {
    background-color: #e64a19;
}
</style>
