<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// Reactive state to store the current time and date for each timezone
const timezones = ref([
    { name: 'UTC', zone: 'UTC', time: '', date: '' },
    { name: 'New York', zone: 'America/New_York', time: '', date: '' },
    { name: 'London', zone: 'Europe/London', time: '', date: '' },
    { name: 'Tokyo', zone: 'Asia/Tokyo', time: '', date: '' },
    { name: 'Sydney', zone: 'Australia/Sydney', time: '', date: '' },
    { name: 'Paris', zone: 'Europe/Paris', time: '', date: '' },
    { name: 'Tehran (Persian)', zone: 'Asia/Tehran', time: '', date: '' },
]);

let intervalId = null; // Variable to hold the interval ID for cleanup

// Function to update the time and date for all timezones
const updateTimes = () => {
    timezones.value = timezones.value.map(tz => {
        const now = new Date();
        const timeOptions = {
            timeZone: tz.zone,
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit',
            hour12: false // Use 24-hour format
        };
        const dateOptions = {
            timeZone: tz.zone,
            weekday: 'short', // e.g., "Mon"
            year: 'numeric',
            month: 'short', // e.g., "Jan"
            day: 'numeric'
        };

        let formattedDate = '';
        if (tz.zone === 'Asia/Tehran') {
            // For Tehran, use 'fa-IR' locale with 'persian' calendar for Shamsi date
            formattedDate = now.toLocaleDateString('fa-IR', {
                timeZone: tz.zone,
                calendar: 'persian',
                weekday: 'long', // e.g., "دوشنبه"
                year: 'numeric',
                month: 'long', // e.g., "اردیبهشت"
                day: 'numeric'
            });
        } else {
            // For other timezones, use 'en-US' locale for Gregorian date
            formattedDate = now.toLocaleDateString('en-US', dateOptions);
        }

        return {
            ...tz,
            time: now.toLocaleTimeString('en-US', timeOptions),
            date: formattedDate
        };
    });
};

// Lifecycle hook: runs after the component is mounted to the DOM
onMounted(() => {
    updateTimes(); // Update times immediately on component mount
    intervalId = setInterval(updateTimes, 1000); // Set up an interval to update times every second
});

// Lifecycle hook: runs before the component is unmounted from the DOM
onUnmounted(() => {
    clearInterval(intervalId); // Clean up the interval when the component unmounts
});
</script>

<template>
    <div class="min-h-screen bg-gradient-to-br from-indigo-900 via-purple-700 to-pink-500 text-white font-inter flex flex-col items-center justify-center p-4">
        <!-- Main title -->
        <h1 class="text-5xl md:text-6xl font-extrabold mb-10 text-center drop-shadow-lg animate-pulse-slow text-yellow-300">
            Global Clock
        </h1>

        <!-- Grid for displaying timezones -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 w-full max-w-5xl">
            <div
                v-for="tz in timezones"
                :key="tz.name"
                class="bg-gray-800 bg-opacity-80 backdrop-blur-md rounded-3xl p-6 shadow-2xl transform hover:scale-105 hover:rotate-1 transition-all duration-500 border-4 border-emerald-400 flex flex-col items-center justify-between animate-fade-in"
            >
                <!-- Timezone name -->
                <h2 class="text-3xl font-bold mb-4 text-center text-teal-300 animate-slide-in">
                    {{ tz.name }}
                </h2>
                <!-- Current date in that timezone -->
                <p class="text-xl font-orbitron tracking-wide text-gray-300 mb-2 animate-fade-in-up text-center">
                    {{ tz.date }}
                </p>
                <!-- Current time in that timezone -->
                <p class="text-6xl font-orbitron tracking-wider text-lime-300 animate-fade-in-up text-center">
                    {{ tz.time }}
                </p>
            </div>
        </div>
    </div>
</template>

<style scoped>
    /* Import Google Font */
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap');

    .font-inter {
        font-family: 'Inter', sans-serif;
    }

    .font-orbitron {
        font-family: 'Orbitron', sans-serif;
    }

    @keyframes pulse-slow {
        0%, 100% {
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.8), 0 0 25px rgba(252, 211, 77, 0.6);
        }
        50% {
            text-shadow: 0 0 20px rgba(255, 255, 255, 1), 0 0 30px rgba(252, 211, 77, 0.9);
        }
    }
    .animate-pulse-slow {
        animation: pulse-slow 3s infinite ease-in-out;
    }

    @keyframes fade-in-up {
        from {
            opacity: 0;
            transform: translateY(20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
    .animate-fade-in-up {
        animation: fade-in-up 0.8s ease-out forwards;
    }

    @keyframes fade-in {
        from {
            opacity: 0;
        }
        to {
            opacity: 1;
        }
    }
    .animate-fade-in {
        animation: fade-in 1s ease-out forwards;
    }

    @keyframes slide-in {
        from {
            opacity: 0;
            transform: translateX(-20px);
        }
        to {
            opacity: 1;
            transform: translateX(0);
        }
    }
    .animate-slide-in {
        animation: slide-in 0.6s ease-out forwards;
    }
</style>
