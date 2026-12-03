<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Pathophysiology Model</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">Mechanical vs. Functional Ankle Instability</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-5 mb-5">
      <!-- Mechanical Instability -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-3">
            <span class="text-[11px] font-bold uppercase tracking-wider text-rose-700 bg-rose-50 px-2.5 py-1 rounded-md">Structural Deficit</span>
            <span class="text-xs text-gray-500 font-semibold">True Laxity</span>
          </div>
          <h5 class="text-base font-bold text-gray-900 mb-2">Mechanical Ankle Instability (MAI)</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            The torn lateral ligaments (ATFL &amp; CFL) heal in an elongated, stretched-out position or fail to bridge the gap altogether.
          </p>
          <ul class="text-xs text-gray-700 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="text-rose-500 font-bold">•</span>
              <span><strong>Positive Anterior Drawer Test:</strong> Excessive forward shift of the talus bone on exam.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-rose-500 font-bold">•</span>
              <span><strong>Talar Tilt Laxity:</strong> Joint physically opens beyond physiological limits during inversion.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-rose-500 font-bold">•</span>
              <span><strong>Associated Lesions:</strong> Synovial impingement, osteophytes, or peroneal tendon tears.</span>
            </li>
          </ul>
        </div>
        <div class="pt-3 border-t border-slate-100 text-xs text-rose-900 bg-rose-50/60 p-2.5 rounded-lg">
          <strong>Primary Solution:</strong> Targeted bracing; anatomic Broström-Gould ligament repair if rehab fails.
        </div>
      </div>

      <!-- Functional Instability -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-3">
            <span class="text-[11px] font-bold uppercase tracking-wider text-amber-800 bg-amber-50 px-2.5 py-1 rounded-md">Sensorimotor Deficit</span>
            <span class="text-xs text-gray-500 font-semibold">Proprioceptive Lag</span>
          </div>
          <h5 class="text-base font-bold text-gray-900 mb-2">Functional Ankle Instability (FAI)</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            Ligament fibres may appear intact on exam, yet damaged microscopic nerve endings fail to alert the brain when the foot tilts.
          </p>
          <ul class="text-xs text-gray-700 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="text-amber-500 font-bold">•</span>
              <span><strong>Delayed Peroneal Reflex:</strong> Outer calf muscles react milliseconds too late to catch a roll.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-500 font-bold">•</span>
              <span><strong>Impaired Single-Leg Balance:</strong> Subjective feeling of "giving way" on uneven pavements or stairs.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-500 font-bold">•</span>
              <span><strong>Proximal Weakness:</strong> Compensatory gluteus medius inhibition altering foot strike angle.</span>
            </li>
          </ul>
        </div>
        <div class="pt-3 border-t border-slate-100 text-xs text-amber-950 bg-amber-50/60 p-2.5 rounded-lg">
          <strong>Primary Solution:</strong> Intensive 12-week sensorimotor, balance, and eccentric peroneal retraining.
        </div>
      </div>
    </div>

    <!-- Combined Consequence Banner -->
    <div class="bg-primary text-white rounded-xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <span class="text-[11px] font-bold uppercase tracking-widest text-emerald-300 block mb-1">Long-Term Joint Protection</span>
        <p class="text-xs sm:text-sm text-white/90 m-0 leading-relaxed">
          In clinical practice, <strong>both deficits often coexist</strong>. Left untreated, repetitive micro-shearing damages the talar dome cartilage—leading to osteochondral defects (OCD) and early ankle arthritis.
        </p>
      </div>
    </div>
  </div>
</template>
