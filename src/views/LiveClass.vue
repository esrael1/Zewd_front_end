<template>
    <div class="h-screen flex flex-col">
        <nav class="bg-gray-900 text-white px-6 py-3 flex justify-between items-center">
            <h1 class="font-bold">Live Class</h1>
            <button @click="$router.go(-1)" class="bg-gray-700 px-3 py-1 rounded text-sm hover:bg-gray-600">Exit Class</button>
        </nav>
        <div id="jitsi-container" class="flex-1 bg-black"></div>
    </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { useAuthStore } from '../stores/auth';
import apiClient from '../services/api';

const route = useRoute();
const router = useRouter();
const authStore = useAuthStore();
let api = null;
const jitsiToken = ref('');

const fetchToken = async () => {
    try {
        const role = authStore.user?.role || 'student';
        const res = await apiClient.get(`/${role}/live-classes/${route.params.meetingId}/token`);
        jitsiToken.value = res.data.token;
    } catch (err) {
        console.error('Failed to fetch Jitsi token', err);
    }
};

onMounted(async () => {
    await fetchToken();
    
    // Load Jitsi script from configured instance
    const jitsiUrl = import.meta.env.VITE_JITSI_URL || 'https://meet.jit.si';
    const script = document.createElement('script');
    script.src = `${jitsiUrl.replace(/\/$/, '')}/external_api.js`;
    script.async = true;
    script.onload = initJitsi;
    document.body.appendChild(script);
});

const initJitsi = () => {
    const jitsiUrl = import.meta.env.VITE_JITSI_URL || 'https://meet.jit.si';
    const domain = jitsiUrl.replace(/^https?:\/\//, '').replace(/\/$/, '');
    
    const options = {
        roomName: route.params.meetingId,
        width: '100%',
        height: '100%',
        parentNode: document.querySelector('#jitsi-container'),
        jwt: jitsiToken.value, // Pass the JWT token here
        configOverwrite: {
            startWithAudioMuted: true,
            startWithVideoMuted: true
        },
        interfaceConfigOverwrite: {
            TOOLBAR_BUTTONS: [
                'microphone', 'camera', 'closedcaptions', 'desktop', 'fullscreen',
                'fodeviceselection', 'hangup', 'profile', 'chat', 'recording',
                'livestreaming', 'etherpad', 'sharedvideo', 'settings', 'raisehand',
                'videoquality', 'filmstrip', 'invite', 'feedback', 'stats', 'shortcuts',
                'tileview', 'videobackgroundblur', 'download', 'help', 'mute-everyone',
                'e2ee'
            ],
        },
    };
    api = new window.JitsiMeetExternalAPI(domain, options);

    // Add listeners for meeting end
    api.addEventListeners({
        videoConferenceTerminated: handleMeetingEnd,
        readyToClose: handleMeetingEnd
    });
};

const handleMeetingEnd = () => {
    const role = authStore.user?.role || 'student';
    const redirectPath = role === 'teacher' ? '/teacher' : '/student';
    
    // Dispose the API and redirect
    if (api) {
        api.dispose();
        api = null;
    }
    router.push(redirectPath);
};

onBeforeUnmount(() => {
    if (api) {
        api.dispose();
    }
});
</script>
