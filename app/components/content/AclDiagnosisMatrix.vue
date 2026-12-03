<template>
  <div class="my-8 bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm not-prose">
    <div class="flex items-center gap-3 mb-6 border-b border-slate-200 pb-4">
      <div class="w-10 h-10 rounded-xl bg-primary/10 text-primary flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
        </svg>
      </div>
      <div>
        <span class="text-xs font-bold text-secondary uppercase tracking-widest block">Diagnostic Triad</span>
        <h4 class="text-lg sm:text-xl font-bold text-gray-900 m-0">How Specialists Confirm an ACL Tear</h4>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <!-- 1. Clinical History -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-primary bg-primary/10 px-2.5 py-1 rounded-md mb-2">
          Step 1: Injury History
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">Classic Non-Contact Triad</h5>
        <ul class="text-xs text-gray-600 space-y-2 p-0 list-none m-0">
          <li>• Non-contact deceleration, pivot, or awkward single-leg landing.</li>
          <li>• Audible or felt internal <strong>"pop"</strong>.</li>
          <li>• Rapid tense swelling (<strong>haemarthrosis</strong>) within 2 to 6 hours.</li>
        </ul>
      </div>

      <!-- 2. Physical Exam -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-secondary bg-secondary/10 px-2.5 py-1 rounded-md mb-2">
          Step 2: Bedside Tests
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">Lachman &amp; Pivot-Shift</h5>
        <ul class="text-xs text-gray-600 space-y-2 p-0 list-none m-0">
          <li>• <strong>Lachman Test (20°–30° flex):</strong> Highest sensitivity (~85–95%) for forward shin translation &amp; soft endpoint.</li>
          <li>• <strong>Pivot-Shift Test:</strong> Highest specificity (~98%) for dynamic rotational instability.</li>
          <li>• <strong>Lever Sign:</strong> Helpful when acute pain causes guarding.</li>
        </ul>
      </div>

      <!-- 3. Imaging -->
      <div class="bg-white rounded-xl p-5 border border-slate-200 shadow-xs">
        <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-emerald-800 bg-emerald-100 px-2.5 py-1 rounded-md mb-2">
          Step 3: X-Ray + 3T MRI
        </span>
        <h5 class="text-base font-bold text-gray-900 mb-2">Structural Confirmation</h5>
        <ul class="text-xs text-gray-600 space-y-2 p-0 list-none m-0">
          <li>• <strong>X-Ray:</strong> Rules out tibial spine avulsion &amp; <strong>Segond fracture</strong> (pathognomonic outer-rim chip).</li>
          <li>• <strong>MRI:</strong> Confirms fibre discontinuity, "kissing" bone bruises, meniscus ramp/root tears, and MCL status.</li>
        </ul>
      </div>
    </div>
  </div>
</template>
