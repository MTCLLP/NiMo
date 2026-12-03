<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Clinical Decision Pathway</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">Elbow UCL Injury: Partial vs. Complete Tear Management</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-5">
      <!-- Partial Proximal/Midsubstance -->
      <div class="bg-white rounded-xl p-5 border border-emerald-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-emerald-800 bg-emerald-50 px-2.5 py-1 rounded-md mb-2">
            Grade 1 – Low-Grade Partial
          </span>
          <h5 class="text-base font-bold text-gray-900 mb-2">Non-Operative Pathway</h5>
          <ul class="text-xs text-gray-600 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="text-emerald-600 font-bold">•</span>
              <span><strong>Rest &amp; Thrower’s Ten Rehab:</strong> 6–12 weeks of throwing rest + flexor-pronator &amp; scapular strengthening.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-emerald-600 font-bold">•</span>
              <span><strong>Biomechanical Correction:</strong> Address hip/core lag and late cocking mechanics.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-emerald-600 font-bold">•</span>
              <span><strong>Adjunct Orthobiologics:</strong> Selected proximal tears may consider ultrasound-guided PRP.</span>
            </li>
          </ul>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-emerald-950 bg-emerald-50/70 p-2 rounded">
          <strong>Target:</strong> Interval throwing program at Weeks 6–10.
        </div>
      </div>

      <!-- High-Grade Partial / Acute Avulsion -->
      <div class="bg-white rounded-xl p-5 border border-amber-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-amber-800 bg-amber-50 px-2.5 py-1 rounded-md mb-2">
            Acute End-Avulsion (Healthy Tissue)
          </span>
          <h5 class="text-base font-bold text-gray-900 mb-2">UCL Repair + Internal Brace</h5>
          <ul class="text-xs text-gray-600 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">•</span>
              <span><strong>Direct Anatomic Reattachment:</strong> Native ligament is anchored back to bone with suture-tape augmentation.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">•</span>
              <span><strong>No Tendon Graft Harvest:</strong> Preserves palmaris longus / gracilis donor sites.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">•</span>
              <span><strong>Best Candidates:</strong> Non-professional or acute avulsion injuries with intact collagen quality.</span>
            </li>
          </ul>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-amber-950 bg-amber-50/70 p-2 rounded">
          <strong>Target:</strong> Accelerated return to sport (~5–7 months).
        </div>
      </div>

      <!-- Complete / Chronic Degenerative -->
      <div class="bg-white rounded-xl p-5 border border-rose-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-rose-800 bg-rose-50 px-2.5 py-1 rounded-md mb-2">
            Complete / Chronic Attrition
          </span>
          <h5 class="text-base font-bold text-gray-900 mb-2">UCL Reconstruction (Tommy John)</h5>
          <ul class="text-xs text-gray-600 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="text-rose-600 font-bold">•</span>
              <span><strong>Tendon Autograft:</strong> Palmaris longus or hamstring gracilis tendon woven through precise bone tunnels.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-rose-600 font-bold">•</span>
              <span><strong>Docking Technique:</strong> Secures graft under physiological tension with minimal ulnar nerve irritation.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-rose-600 font-bold">•</span>
              <span><strong>Best Candidates:</strong> Competitive overhead throwers (cricket fast bowlers, javelin, baseball) failing rehab.</span>
            </li>
          </ul>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-rose-950 bg-rose-50/70 p-2 rounded">
          <strong>Target:</strong> Full competitive throwing at 9–12+ months.
        </div>
      </div>
    </div>
  </div>
</template>
