<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Surgical Selection Algorithm</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">Cartilage Restoration: Defect Size vs. Technique</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-4">
      <!-- Marrow Stimulation -->
      <div class="bg-white rounded-xl p-4 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-sky-800 bg-sky-50 px-2.5 py-1 rounded-md mb-2">
            &lt; 2 cm² Defect
          </span>
          <h5 class="text-sm font-bold text-gray-900 mb-1.5">Microfracture &amp; AMIC</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            Tiny channels in subchondral bone release marrow stem cells; modern collagen scaffolds (AMIC) stabilize the clot.
          </p>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-gray-700">
          <strong>Tissue:</strong> Fibrocartilage / Hybrid<br />
          <strong>Stage:</strong> Single keyhole surgery
        </div>
      </div>

      <!-- OATS -->
      <div class="bg-white rounded-xl p-4 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-emerald-800 bg-emerald-50 px-2.5 py-1 rounded-md mb-2">
            1 – 2.5 cm² Defect
          </span>
          <h5 class="text-sm font-bold text-gray-900 mb-1.5">OATS / Mosaicplasty</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            Transfers healthy cylindrical plugs of living hyaline cartilage and bone from a low-load zone into the defect.
          </p>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-gray-700">
          <strong>Tissue:</strong> True Hyaline Cartilage<br />
          <strong>Ideal For:</strong> High-demand athletes
        </div>
      </div>

      <!-- MACI -->
      <div class="bg-white rounded-xl p-4 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-indigo-800 bg-indigo-50 px-2.5 py-1 rounded-md mb-2">
            &gt; 2 – 4+ cm² Defect
          </span>
          <h5 class="text-sm font-bold text-gray-900 mb-1.5">MACI (Cell Therapy)</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            Patient’s own chondrocytes are biopsied, expanded in a lab on a biological membrane, and implanted into large defects.
          </p>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-gray-700">
          <strong>Tissue:</strong> Hyaline-like Cartilage<br />
          <strong>Stage:</strong> Two-stage biological repair
        </div>
      </div>

      <!-- OCA -->
      <div class="bg-white rounded-xl p-4 border border-slate-200 shadow-xs flex flex-col justify-between">
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-amber-800 bg-amber-50 px-2.5 py-1 rounded-md mb-2">
            &gt; 2.5 cm² + Bone Loss
          </span>
          <h5 class="text-sm font-bold text-gray-900 mb-1.5">Osteochondral Allograft</h5>
          <p class="text-xs text-gray-600 leading-relaxed mb-3">
            Size-matched donor bone-and-cartilage graft reconstructs deep osteochondral craters or failed prior repairs.
          </p>
        </div>
        <div class="pt-2.5 border-t border-slate-100 text-[11px] text-gray-700">
          <strong>Tissue:</strong> Mature Hyaline + Bone<br />
          <strong>Stage:</strong> Single-stage structural fix
        </div>
      </div>
    </div>

    <p class="text-xs text-gray-500 m-0 pt-2 border-t border-slate-200">
      <strong>Prerequisite Rule:</strong> Every successful cartilage restoration requires normal limb alignment, intact ligaments (ACL), and functional meniscal shock absorption.
    </p>
  </div>
</template>
