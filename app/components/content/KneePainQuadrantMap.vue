<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Diagnostic Localization</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">Athletic Knee Pain Map: Where Does It Hurt?</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
      <!-- Anterior -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold uppercase tracking-wider text-primary bg-primary/10 px-2.5 py-1 rounded-md">1. Anterior (Front)</span>
          <span class="text-xs text-gray-400">Stairs, Squats &amp; Jumping</span>
        </div>
        <ul class="text-xs text-gray-700 space-y-2 mt-3 p-0 list-none">
          <li><strong>Patellofemoral Pain (Runner’s Knee):</strong> Diffuse ache behind or around the kneecap during stairs or prolonged sitting.</li>
          <li><strong>Patellar Tendinopathy (Jumper’s Knee):</strong> Pinpoint pain right at the lower pole of the kneecap on explosive takeoff/landing.</li>
          <li><strong>Fat Pad Impingement / Plica:</strong> Sharp pinching just below the kneecap on full knee extension.</li>
        </ul>
      </div>

      <!-- Medial -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold uppercase tracking-wider text-secondary bg-secondary/10 px-2.5 py-1 rounded-md">2. Medial (Inner Side)</span>
          <span class="text-xs text-gray-400">Twisting &amp; Valgus Force</span>
        </div>
        <ul class="text-xs text-gray-700 space-y-2 mt-3 p-0 list-none">
          <li><strong>Medial Meniscus Tear:</strong> Joint-line tenderness, mechanical clicking, locking, or pain during deep squats.</li>
          <li><strong>MCL Sprain:</strong> Inner ligament tenderness following a blow to the outer knee or awkward cut.</li>
          <li><strong>Pes Anserine Bursitis:</strong> Pain 4–5 cm below the inner joint line in distance runners and swimmers.</li>
        </ul>
      </div>

      <!-- Lateral -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold uppercase tracking-wider text-amber-800 bg-amber-100 px-2.5 py-1 rounded-md">3. Lateral (Outer Side)</span>
          <span class="text-xs text-gray-400">Downhill Running &amp; Pivoting</span>
        </div>
        <ul class="text-xs text-gray-700 space-y-2 mt-3 p-0 list-none">
          <li><strong>IT Band Syndrome:</strong> Sharp, burning outer-knee pain starting at a predictable distance into a run.</li>
          <li><strong>Lateral Meniscus Tear:</strong> Common alongside acute ACL sprains in young pivoting athletes.</li>
          <li><strong>Posterolateral Corner (PLC):</strong> High-energy hyperextension/varus injury causing severe outer instability.</li>
        </ul>
      </div>

      <!-- Deep / Posterior -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold uppercase tracking-wider text-rose-800 bg-rose-100 px-2.5 py-1 rounded-md">4. Deep Central / Posterior</span>
          <span class="text-xs text-gray-400">Pop, Effusion &amp; Giving Way</span>
        </div>
        <ul class="text-xs text-gray-700 space-y-2 mt-3 p-0 list-none">
          <li><strong>ACL Rupture:</strong> Audible/felt "pop" during a pivot or landing, rapid swelling within hours, rotational giving way.</li>
          <li><strong>PCL Injury:</strong> Dashboard or direct shin blow on a bent knee causing posterior ache and downhill instability.</li>
          <li><strong>Osteochondral Defect / Root Tear:</strong> Deep load-bearing ache or sudden pop at the back of the knee.</li>
        </ul>
      </div>
    </div>
  </div>
</template>
