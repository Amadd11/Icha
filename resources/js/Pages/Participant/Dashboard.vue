<script setup>
import { computed } from 'vue';
import { Head, Link } from '@inertiajs/vue3';
import ParticipantLayout from '@/Layouts/ParticipantLayout.vue';
import ParticipantProgress from '@/Components/Dashboard/ParticipantProgress.vue';
import StatusCard from '@/Components/Dashboard/StatusCard.vue';
import { formatDateTime } from '@/Utils/formatters';

const props = defineProps({
    user: Object,
    activeConference: Object,
    activeRegistration: Object,
    payment: Object,
    paymentStatus: String,
    abstract: Object,
    hasCertificate: Boolean,
    stages: Array,
    nextAction: Object,
    nearestDeadline: Object,
});

const isPaid = computed(() => {
    return props.paymentStatus === 'paid' || props.paymentStatus === 'verified' || props.payment?.status === 'verified';
});

const attendanceMode = computed(() => {
    const fee = props.activeRegistration?.registrationFee || props.activeRegistration?.registration_fee;
    return fee?.mode || null;
});

const isOnline = computed(() => attendanceMode.value === 'online');
const isOffline = computed(() => attendanceMode.value === 'offline');
</script>

<template>
    <Head title="Dashboard" />

    <ParticipantLayout>
        <div class="space-y-6">
            <!-- Welcome Header Banner -->
            <div class="animate-fade-in-up rounded-3xl bg-gradient-to-r from-sidebar via-purple-900 to-primary p-6 md:p-8 text-white shadow-xl shadow-purple-950/20 flex flex-col md:flex-row md:items-center md:justify-between gap-6 border border-purple-800/40 relative overflow-hidden group">
                <div class="relative z-10 flex flex-col sm:flex-row sm:items-center gap-5">
                    <img src="/assets/logo/logo-icha-10th.png" alt="ICHA 10th Logo" class="h-12 sm:h-14 md:h-16 w-auto object-contain shrink-0 drop-shadow-md" />
                    <div>
                        <span class="inline-block rounded-full bg-gold/20 px-3 py-1 text-[11px] font-black text-gold border border-gold/40 mb-2 uppercase tracking-wider shadow-xs">
                            {{ props.activeConference?.title || 'ICHA 2026' }} Participant Portal
                        </span>
                        <h1 class="text-2xl md:text-3xl font-black tracking-tight text-white">
                            Welcome back, {{ props.user?.name || 'Participant' }}!
                        </h1>
                        <p class="mt-1 text-xs md:text-sm text-purple-100/90 max-w-xl font-medium">
                            {{ props.activeConference?.theme || 'Healthcare Administration for a Sustainable Future' }}
                        </p>
                    </div>
                </div>

                <div v-if="props.nearestDeadline" class="relative z-10 shrink-0 rounded-2xl bg-white/10 p-4.5 border border-white/15 text-center md:text-right backdrop-blur-xs transition-all group-hover:bg-white/15">
                    <span class="block text-[10px] font-extrabold uppercase tracking-wider text-purple-200">Nearest Deadline</span>
                    <span class="block text-sm font-bold text-white mt-0.5">{{ props.nearestDeadline.title }}</span>
                    <span class="block text-xs text-gold font-black mt-0.5">{{ props.nearestDeadline.date }}</span>
                </div>
            </div>

            <!-- Next Action Required Banner -->
            <div v-if="props.nextAction" class="animate-fade-in-scale animation-delay-100 rounded-3xl border-2 border-purple-200/80 bg-purple-50/70 p-6 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 shadow-sm hover:shadow-md transition-all">
                <div class="flex items-start gap-4">
                    <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-2xl bg-primary text-gold font-black text-sm shadow-md animate-pulse">
                        ➜
                    </div>
                    <div>
                        <h3 class="text-sm font-black text-purple-950">Next Action: {{ props.nextAction.title }}</h3>
                        <p class="text-xs text-purple-800 mt-0.5 font-medium">{{ props.nextAction.description }}</p>
                    </div>
                </div>

                <Link
                    v-if="props.nextAction.url"
                    :href="props.nextAction.url"
                    class="inline-flex shrink-0 items-center justify-center rounded-2xl bg-gold hover:bg-gold-dark px-6 py-3 text-xs font-semibold text-slate-950 transition-all duration-300 hover:shadow-md hover:-translate-y-0.5 cursor-pointer"
                >
                    {{ props.nextAction.button_label }} 
                </Link>
            </div>

            <!-- Online Conference / Zoom Meeting Banner (Active when paid and selected online package) -->
            <div
                v-if="isPaid && isOnline && props.activeConference?.zoom_link"
                class="animate-fade-in-scale animation-delay-100 rounded-3xl border-2 border-emerald-200/90 bg-emerald-50/80 p-5 md:p-6 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 shadow-sm"
            >
                <div class="flex items-center gap-4">
                    <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-emerald-600 text-white shadow-md">
                        <span class="material-symbols-outlined text-[26px]">videocam</span>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h3 class="text-sm font-black text-emerald-950">Online Conference / Zoom Link</h3>
                            <span class="inline-flex items-center rounded-full bg-emerald-100 text-emerald-800 px-2 py-0.5 text-[10px] font-black uppercase tracking-wider border border-emerald-200">
                                Active Room
                            </span>
                        </div>
                        <p class="text-xs text-emerald-800 mt-0.5 font-medium">Tautan resmi konferensi virtual dan sesi presentasi online {{ props.activeConference?.title || 'ICHA' }}.</p>
                    </div>
                </div>

                <a
                    :href="props.activeConference.zoom_link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex shrink-0 items-center justify-center gap-2 rounded-2xl bg-emerald-600 hover:bg-emerald-700 px-6 py-3 text-xs font-semibold text-white transition-all cursor-pointer shadow-sm hover:shadow"
                >
                    <span>Join Zoom Meeting</span>
                    <span class="material-symbols-outlined text-[16px]">open_in_new</span>
                </a>
            </div>

            <!-- Onsite Conference / Venue Pass Banner (Active when paid and selected offline package) -->
            <div
                v-else-if="isPaid && isOffline && (props.activeConference?.venue || props.activeConference?.city)"
                class="animate-fade-in-scale animation-delay-100 rounded-3xl border-2 border-sky-200/90 bg-sky-50/80 p-5 md:p-6 flex items-center gap-4 shadow-sm"
            >
                <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-sky-600 text-white shadow-md">
                    <span class="material-symbols-outlined text-[26px]">location_on</span>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h3 class="text-sm font-black text-sky-950">Onsite Conference / Venue Location</h3>
                        <span class="inline-flex items-center rounded-full bg-sky-100 text-sky-800 px-2 py-0.5 text-[10px] font-black uppercase tracking-wider border border-sky-200">
                            Offline Pass Confirmed
                        </span>
                    </div>
                    <p class="text-xs text-sky-900 mt-0.5 font-medium">
                        <span class="font-bold">{{ props.activeConference?.venue }}</span>
                        <span v-if="props.activeConference?.address"> — {{ props.activeConference.address }}</span>
                        <span v-if="props.activeConference?.city">, {{ props.activeConference.city }}</span>
                    </p>
                </div>
            </div>

            <!-- Sequential Journey Stage Tracker -->
            <ParticipantProgress :stages="props.stages" />

            <!-- Detailed Status Grid -->
            <div>
                <div class="flex items-center justify-between mb-3">
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">Detailed Submission & Registration Status</h3>
                </div>
                <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
                    <StatusCard
                        class="table-row-stagger"
                        style="animation-delay: 150ms"
                        title="Registration Category"
                        :status="props.activeRegistration ? 'Registered' : 'Not Registered'"
                        :description="props.activeRegistration ? ('Category: ' + (props.activeRegistration.registrationFee?.name || props.activeRegistration.registration_fee?.name || 'Standard')) : 'Please complete conference registration.'"
                        :variant="props.activeRegistration ? 'success' : 'default'"
                    />
                    <StatusCard
                        class="table-row-stagger"
                        style="animation-delay: 280ms"
                        title="Payment Receipt"
                        :status="props.paymentStatus || 'unpaid'"
                        :description="isPaid ? ('Approved: ' + (props.payment?.verified_at ? formatDateTime(props.payment.verified_at) : 'Confirmed')) : (props.paymentStatus === 'waiting_verification' || props.paymentStatus === 'pending' ? ('Submitted: ' + formatDateTime(props.payment?.paid_at || props.payment?.created_at)) : (props.abstract?.status === 'accepted' ? 'Payment Unlocked - Select package & pay' : (props.activeRegistration ? 'Upload payment receipt to verify' : ($page.props.auth?.user?.is_presenter ? 'Unlocked after abstract acceptance' : 'Select ticket package & proceed to payment'))))"
                        :variant="isPaid ? 'success' : (props.paymentStatus === 'waiting_verification' || props.paymentStatus === 'pending' ? 'warning' : 'default')"
                    />

                    <!-- Presenter Only Cards -->
                    <template v-if="$page.props.auth?.user?.is_presenter">
                        <StatusCard
                            class="table-row-stagger"
                            style="animation-delay: 410ms"
                            title="Abstract Submission"
                            :status="props.abstract ? props.abstract.status.replace('_', ' ') : 'not submitted'"
                            :description="props.abstract ? ('Code: ' + props.abstract.abstract_code) : 'Call for Abstract is open'"
                            :variant="props.abstract?.status === 'accepted' ? 'success' : (props.abstract ? 'warning' : 'default')"
                        />
                        <StatusCard
                            class="table-row-stagger"
                            style="animation-delay: 540ms"
                            title="Review Decision"
                            :status="props.abstract ? (props.abstract.status === 'revision_required' ? 'Revision Required' : (props.abstract.status === 'accepted' ? 'Accepted' : (props.abstract.status === 'rejected' ? 'Rejected' : 'Under Review'))) : 'Pending Submission'"
                            :description="props.abstract?.status === 'accepted' ? 'Abstract Accepted - Ready for Payment' : (props.abstract?.status === 'revision_required' ? 'Revisions Requested by Reviewers' : (props.abstract?.status === 'rejected' ? 'Abstract Not Accepted' : 'Awaiting Peer Review Decision'))"
                            :variant="props.abstract?.status === 'accepted' ? 'success' : (props.abstract?.status === 'revision_required' ? 'warning' : (props.abstract?.status === 'rejected' ? 'danger' : 'default'))"
                        />
                        <StatusCard
                            class="table-row-stagger"
                            style="animation-delay: 670ms"
                            title="Presentation Status"
                            :status="props.abstract?.status === 'accepted' ? 'eligible' : 'pending'"
                            :description="props.abstract?.status === 'accepted' ? 'Author Presentation Eligible' : 'Schedule to be announced post abstract acceptance'"
                            :variant="props.abstract?.status === 'accepted' ? 'success' : 'default'"
                        />
                    </template>

                    <!-- Non-Presenter Attendance Card -->
                    <template v-else>
                        <StatusCard
                            class="table-row-stagger"
                            style="animation-delay: 410ms"
                            title="Conference Pass"
                            :status="props.paymentStatus === 'verified' ? 'confirmed' : 'pending'"
                            :description="props.paymentStatus === 'verified' ? 'Attendance Confirmed for Conference' : 'Available upon payment verification'"
                            :variant="props.paymentStatus === 'verified' ? 'success' : 'default'"
                        />
                    </template>

                    <StatusCard
                        class="table-row-stagger"
                        style="animation-delay: 800ms"
                        title="E-Certificate"
                        :status="props.hasCertificate ? 'issued' : 'locked'"
                        :description="props.hasCertificate ? 'Verified E-Certificate Ready to Download' : 'Available post-conference'"
                        :variant="props.hasCertificate ? 'success' : 'default'"
                    />
                </div>
            </div>
        </div>
    </ParticipantLayout>
</template>
