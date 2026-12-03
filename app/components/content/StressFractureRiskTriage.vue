<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Anatomical Triage</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">High-Risk vs. Low-Risk Stress Fractures</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
      <!-- Low-Risk Sites -->
      <div class="bg-emerald-50/70 rounded-xl p-5 border-2 border-emerald-300 shadow-xs flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs font-bold uppercase tracking-wider text-emerald-900 bg-emerald-200/70 px-2.5 py-1 rounded-md">
              Low-Risk Sites (Compression Side)
            </span>
          </div>
          <p class="text-xs text-emerald-900 mb-3 leading-relaxed">
            Rich vascular blood supply and compressive mechanical forces naturally push the bone edges together, promoting reliable union.
          </p>
          <ul class="text-xs text-emerald-950 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="font-bold text-emerald-600">✓</span>
              <span><strong>Posteromedial Tibia:</strong> Classic runner’s shin stress injury (most common).</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-emerald-600">✓</span>
              <span><strong>2nd, 3rd &amp; 4th Metatarsal Shafts:</strong> Forefoot "march fractures" in runners and dancers.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-emerald-600">✓</span>
              <span><strong>Distal Fibula &amp; Calcaneus:</strong> Outer ankle and heel bone compression zones.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-emerald-600">✓</span>
              <span><strong>Inferomedial Femoral Neck:</strong> Compression side of the hip neck.</span>
            </li>
          </ul>
        </div>
        <div class="text-xs font-semibold text-emerald-950 bg-emerald-100 p-2.5 rounded-lg">
          <strong>Typical Protocol:</strong> Protected weight-bearing or walking boot for 4–8 weeks + progressive load return.
        </div>
      </div>

      <!-- High-Risk Sites -->
      <div class="bg-rose-50/70 rounded-xl p-5 border-2 border-rose-300 shadow-xs flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-900 bg-rose-200/70 px-2.5 py-1 rounded-md">
              High-Risk Sites (Tension / Watershed)
            </span>
          </div>
          <p class="text-xs text-rose-900 mb-3 leading-relaxed">
            Poor blood supply ("watershed zones") and distractional tensile forces pull the crack apart—high risk of delayed union or complete fracture.
          </p>
          <ul class="text-xs text-rose-950 space-y-2 mb-4 p-0 list-none">
            <li class="flex items-start gap-2">
              <span class="font-bold text-rose-600">!</span>
              <span><strong>Superolateral Femoral Neck:</strong> Tension-side hip crack—risk of displaced hip fracture.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-rose-600">!</span>
              <span><strong>Anterior Tibial Cortex:</strong> "Dreaded black line" on X-ray in jumping athletes.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-rose-600">!</span>
              <span><strong>Tarsal Navicular &amp; Base of 5th Metatarsal:</strong> Poorly vascularized midfoot/outer foot zones.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="font-bold text-rose-600">!</span>
              <span><strong>Medial Malleolus &amp; Great Toe Sesamoids:</strong> High shear stress in cutting/sprinting athletes.</span>
            </li>
          </ul>
        </div>
        <div class="text-xs font-semibold text-rose-950 bg-rose-100 p-2.5 rounded-lg">
          <strong>Typical Protocol:</strong> Strict non-weight-bearing on crutches or early internal screw fixation to safeguard return to sport.
        </div>
      </div>
    </div>
  </div>
</template>
