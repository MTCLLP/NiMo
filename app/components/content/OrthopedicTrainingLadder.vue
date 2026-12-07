<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5z" />
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Medical Training Pathway</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">How an Orthopedic Surgeon Becomes a Sports Orthopedic Specialist</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-slate-700 bg-slate-100 px-2.5 py-1 rounded-md mb-2">
          Stage 1 • Foundation
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">M.B.B.S. Medical Degree</h5>
        <p class="text-xs text-gray-600 leading-relaxed m-0">
          5.5 years of comprehensive medical and surgical training covering general medicine, anatomy, and emergency trauma.
        </p>
      </div>

      <div class="bg-white rounded-xl p-5 border border-primary/30 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-primary bg-primary/10 px-2.5 py-1 rounded-md mb-2">
          Stage 2 • Core Specialty
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">M.S. / D.N.B. Orthopaedics</h5>
        <p class="text-xs text-gray-600 leading-relaxed m-0">
          3+ years of specialist residency treating <strong>all everyday orthopedic conditions</strong>: fractures, osteoarthritis, joint replacements, spine/neck aches, and age-related joint wear.
        </p>
      </div>

      <div class="bg-white rounded-xl p-5 border-2 border-emerald-400 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-emerald-800 bg-emerald-100 px-2.5 py-1 rounded-md mb-2">
          Stage 3 • Additional Sub-Specialty
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">Sports &amp; Arthroscopy Fellowship</h5>
        <p class="text-xs text-gray-600 leading-relaxed m-0">
          Extra international training in <strong>keyhole (arthroscopic) surgery</strong> for ligaments (ACL), menisci, rotator cuff tears, and joint preservation—building <em>on top of</em> core orthopedics.
        </p>
      </div>
    </div>
  </div>
</template>
