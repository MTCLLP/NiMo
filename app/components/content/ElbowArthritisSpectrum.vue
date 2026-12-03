<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Stepwise Treatment Ladder</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">Elbow Arthritis: Matching Stage to Treatment</h4>
      </div>
    </div>

    <div class="space-y-4">
      <!-- Stage 1 -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 flex flex-col sm:flex-row gap-4 sm:items-center justify-between">
        <div class="sm:w-1/3">
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-md">Early / Mild Wear</span>
          <h5 class="text-base font-bold text-gray-900 mt-2 mb-0">Conservative Management</h5>
        </div>
        <p class="text-xs sm:text-sm text-gray-600 sm:w-2/3 m-0 leading-relaxed">
          Activity modification (limiting heavy axial gym loading), gentle range-of-motion stretching, short-course anti-inflammatory care, and selective intra-articular injections to calm synovial flare-ups without surgery.
        </p>
      </div>

      <!-- Stage 2 -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 flex flex-col sm:flex-row gap-4 sm:items-center justify-between">
        <div class="sm:w-1/3">
          <span class="text-xs font-bold uppercase tracking-wider text-amber-800 bg-amber-50 px-2.5 py-1 rounded-md">Impingement &amp; Locking</span>
          <h5 class="text-base font-bold text-gray-900 mt-2 mb-0">Arthroscopic Osteocapsular Debridement (OK Procedure)</h5>
        </div>
        <p class="text-xs sm:text-sm text-gray-600 sm:w-2/3 m-0 leading-relaxed">
          Keyhole removal of anterior/posterior bone spurs (osteophytes) and loose fragments plus contracted capsule release—restoring 20°–35° of flexion/extension and relieving end-range impingement pain while preserving your native joint.
        </p>
      </div>

      <!-- Stage 3 -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 flex flex-col sm:flex-row gap-4 sm:items-center justify-between">
        <div class="sm:w-1/3">
          <span class="text-xs font-bold uppercase tracking-wider text-rose-800 bg-rose-50 px-2.5 py-1 rounded-md">End-Stage Bone-on-Bone</span>
          <h5 class="text-base font-bold text-gray-900 mt-2 mb-0">Interposition vs. Total Elbow Arthroplasty</h5>
        </div>
        <p class="text-xs sm:text-sm text-gray-600 sm:w-2/3 m-0 leading-relaxed">
          In younger heavy-labouring adults, biological interposition arthroplasty avoids lifetime lifting limits; in older low-demand patients with severe inflammatory or post-traumatic destruction, Total Elbow Replacement restores pain-free daily motion.
        </p>
      </div>
    </div>
  </div>
</template>
