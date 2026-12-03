<script setup lang="ts">
import { useHead } from "#imports";

useHead({
  title:
    "Joint Replacement Surgery in Mumbai | Knee & Hip Arthroplasty | Dr. Nihar Modi",
  meta: [
    {
      name: "description",
      content:
        "Total & Partial Knee Replacement and Hip Arthroplasty in Mumbai & Bandra by Dr. Nihar Modi. Joint preservation first, multimodal pain relief & early walking protocols at Holy Family, Lilavati & S. L. Raheja Hospital.",
    },
  ],
});

const faqs = [
  {
    q: "When is joint replacement surgery actually necessary instead of physiotherapy or arthroscopy?",
    a: "Joint replacement is recommended only when severe, end-stage bone-on-bone arthritis (Kellgren-Lawrence Grade 4) causes persistent pain at rest or night, markedly limits daily walking, and has failed structured non-surgical care (strengthening, weight optimization, and targeted injections). Keyhole arthroscopy is generally ineffective for diffuse osteoarthritis.",
  },
  {
    q: "What is the difference between Partial (Unicompartmental) and Total Knee Replacement?",
    a: "If cartilage wear is strictly isolated to one compartment of the knee (most often the inner medial side) and the ACL ligament is intact, a Partial Knee Replacement resurfaces only that worn side—preserving healthy ligaments and natural knee kinematics. Total Knee Replacement resurfaces all three compartments when arthritis is widespread.",
  },
  {
    q: "How soon after knee or hip replacement surgery can patients walk?",
    a: "With modern multimodal nerve-block analgesia and tissue-sparing surgical protocols, most medically fit patients stand and take assisted steps within 4 to 24 hours of surgery, climb basic stairs prior to discharge (around Day 2–3), and progress steadily with outpatient physiotherapy.",
  },
  {
    q: "How long do modern knee and hip replacement implants last?",
    a: "Contemporary national joint registry data (including UK NJR and Australian AOANJRR) demonstrate that over 85% to 90% of modern total knee and total hip replacements continue to function smoothly at 15 to 20 years after surgery.",
  },
  {
    q: "Which hospitals in Mumbai does Dr. Nihar Modi perform joint replacements at?",
    a: "Arthroplasty procedures are performed in modular laminar-flow operating suites across Holy Family Hospital (Bandra West), Lilavati Hospital (Bandra West), S. L. Raheja Hospital (Mahim), and Apollo Spectra Hospitals (Tardeo & Santacruz West).",
  },
];

useSchemaOrg([
  defineWebPage({
    name: "Joint Replacement Surgery in Mumbai | Dr. Nihar Modi",
    description:
      "Total Knee Replacement, Partial Knee Replacement, Total Hip Replacement, and Shoulder Arthroplasty in Bandra and Mumbai.",
  }),
  {
    "@type": "MedicalProcedure",
    name: "Joint Replacement Surgery (Knee, Hip & Shoulder Arthroplasty)",
    procedureType: "SurgicalProcedure",
    bodyLocation: "Knee, Hip, and Shoulder Joints",
    howPerformed:
      "Resurfacing of arthritic joint cartilage and bone using biocompatible metal-alloy and highly cross-linked polyethylene prostheses with multimodal pain protocols and early mobilization.",
  },
  ...faqs.map((f) =>
    defineQuestion({
      name: f.q,
      acceptedAnswer: f.a,
    }),
  ),
]);
</script>

<template>
  <main>
    <PageHeader
      title="Joint Replacement Surgery in Mumbai"
      :breadcrumbs="[
        { name: 'Home', path: '/' },
        { name: 'Procedures', path: '/procedures' },
        {
          name: 'Joint Replacement',
          path: '/procedures/joint-replacement-surgery-mumbai',
        },
      ]"
    />

    <div class="bg-white min-h-screen pb-20 md:pb-32 pt-12 md:pt-20">
      <section class="container mx-auto px-6 max-w-4xl">
        <div class="inline-flex items-center gap-2 mb-4">
          <span class="w-8 h-[2px] bg-secondary"></span>
          <span class="text-xs font-bold tracking-widest text-secondary uppercase">
            Arthroplasty &amp; Early Mobility • Bandra &amp; Mumbai
          </span>
        </div>

        <h2 class="text-3xl md:text-5xl font-mirage text-primary mb-6 leading-tight">
          Knee, Hip &amp; Shoulder Joint Replacement Surgery
        </h2>

        <div class="prose prose-lg max-w-none text-gray-600 space-y-6">
          <p>
            When advanced osteoarthritis, inflammatory arthritis, or avascular necrosis wears away the smooth articular cartilage inside a weight-bearing joint, everyday movements—walking to the kitchen, climbing stairs, or sleeping comfortably through the night—can become persistently painful [1].
          </p>
          <p>
            <strong>Dr. Nihar Modi</strong>, <NuxtLink to="/orthopedic-surgeon-bandra" class="text-secondary font-semibold hover:underline">Orthopedic &amp; Sports Surgeon in Bandra, Mumbai</NuxtLink>, brings sub-specialty fellowship training from the <strong>Australian Orthopaedic Association (Sydney)</strong> and the <strong>Royal College of Surgeons (England)</strong> to knee, hip, and shoulder arthroplasty. Guided by a <strong>joint-preservation-first</strong> ethos, surgery is advised only after non-operative treatments—or joint-preserving options such as <NuxtLink to="/procedures/cartilage-restoration-mumbai" class="text-secondary font-semibold hover:underline">cartilage restoration</NuxtLink> and corrective osteotomy—are no longer suitable.
          </p>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Arthroscopy vs. Joint Replacement: Knowing the Difference
          </h2>
          <p>
            A frequent question patients ask is whether a painful arthritic knee can simply be "cleaned out" with keyhole surgery. International randomized trials confirm that routine arthroscopic washout offers no sustained benefit for diffuse bone-on-bone osteoarthritis [2]. Explore our detailed comparison on
            <NuxtLink to="/blog/knee-replacement-vs-arthroscopy" class="text-secondary font-semibold hover:underline">Knee Replacement vs. Arthroscopy</NuxtLink>
            to understand which option fits your X-ray stage.
          </p>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Joint Replacement Procedures Offered
          </h2>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-5 my-6 not-prose">
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">
                Total Knee Replacement (TKR)
              </h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Resurfaces worn femoral, tibial, and patellar joint surfaces with biocompatible cobalt-chrome/titanium alloy components and a high-wear-resistant polyethylene bearing, correcting bow-leg or knock-knee deformity and restoring stable walking alignment [1].
              </p>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">
                Partial (Unicompartmental) Knee Replacement
              </h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                When wear is strictly confined to a single compartment (typically medial) with an intact ACL, resurfacing only the affected side preserves healthy native ligaments, smaller incisions, and natural knee feel [3].
              </p>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">
                Total Hip Replacement (THR)
              </h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Replaces the arthritic ball and socket in end-stage hip osteoarthritis or avascular necrosis (AVN) using modern ceramic-on-polyethylene bearings engineered for low wear and smooth range of motion [1].
              </p>
            </div>

            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">
                Anatomic &amp; Reverse Shoulder Arthroplasty
              </h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Indicated for severe glenohumeral arthritis, cuff-tear arthropathy, or complex irreparable proximal humerus fractures—restoring overhead function and eliminating chronic night pain.
              </p>
            </div>
          </div>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Multimodal Pain Control &amp; Early Mobilization Pathway
          </h2>
          <p>
            Modern joint replacement hospital stays in Mumbai rely on Enhanced Recovery After Surgery (ERAS) pathways designed to reduce surgical stress and get you moving safely early on [4]:
          </p>
          <ul class="list-disc pl-6 space-y-2">
            <li>
              <strong>Targeted Regional Nerve Blocks:</strong> Ultrasound-guided sensory nerve blocks (such as adductor canal blocks) relieve post-operative pain while preserving quadriceps muscle power so you can stand early.
            </li>
            <li>
              <strong>Blood-Conservation &amp; Minimal Soft-Tissue Trauma:</strong> Routine use of tranexamic acid and muscle-sparing exposure drastically reduces blood loss and post-operative bruising.
            </li>
            <li>
              <strong>Same-Day / Next-Day Standing:</strong> Patients typically stand and take assisted steps with a walker within 4 to 24 hours, returning home in 2 to 4 days depending on medical fitness [4].
            </li>
            <li>
              <strong>Structured Recovery &amp; Nutrition:</strong> Supported by our <NuxtLink to="/blog/post-surgery-rehab-timeline-knee" class="text-secondary font-semibold hover:underline">knee surgery rehabilitation roadmap</NuxtLink> and <NuxtLink to="/blog/nutrition-for-faster-orthopaedic-recovery" class="text-secondary font-semibold hover:underline">orthopaedic recovery nutrition guide</NuxtLink>.
            </li>
          </ul>

          <h2 class="text-2xl font-bold text-gray-800 mt-12 mb-4">
            Frequently Asked Questions
          </h2>
          <div class="space-y-4 not-prose">
            <div v-for="faq in faqs" :key="faq.q" class="p-5 rounded-xl bg-slate-50 border border-slate-200/80">
              <h3 class="text-base font-bold text-primary mb-1.5">{{ faq.q }}</h3>
              <p class="text-sm text-gray-600 leading-relaxed">{{ faq.a }}</p>
            </div>
          </div>

          <hr class="my-10 border-gray-200" />

          <div class="text-sm text-gray-500">
            <h4 class="font-bold mb-2">References:</h4>
            <ol class="list-decimal pl-5 space-y-1.5">
              <li>
                Ethgen O, Bruyère O, Richy F, Dardennes C, Reginster JY. Health-related quality of life in total hip and total knee arthroplasty. A qualitative and systematic review of the literature. <em>J Bone Joint Surg Am</em>. 2004;86(5):963-974.
              </li>
              <li>
                Thorlund JB, Juhl CB, Roos EM, Lohmander LS. Arthroscopic surgery for degenerative knee: systematic review and meta-analysis of benefits and harms. <em>BMJ</em>. 2015;350:h2747.
              </li>
              <li>
                Liddle AD, Judge A, Pandit H, Murray DW. Adverse outcomes after total and unicompartmental knee replacement in 101,330 matched patients: a study of data from the National Joint Registry for England and Wales. <em>Lancet</em>. 2014;384(9952):1437-1445.
              </li>
              <li>
                Kehlet H. Fast-track hip and knee arthroplasty. <em>Lancet</em>. 2013;381(9878):1600-1602.
              </li>
            </ol>
          </div>
        </div>

        <div class="mt-12 bg-gray-50 p-8 rounded-2xl border border-gray-100">
          <h3 class="text-2xl font-bold text-gray-800 mb-6">
            Explore Related Procedures &amp; Guides
          </h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <NuxtLink to="/procedures/knee-surgery" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Comprehensive Knee Surgery</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/procedures/cartilage-restoration-mumbai" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Cartilage Restoration (Pre-Arthritis)</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/blog/myths-about-orthopaedic-surgery" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">8 Myths About Orthopaedic Surgery</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/orthopedic-surgeon-bandra" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Orthopedic Surgeon in Bandra</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
          </div>
        </div>

        <div class="mt-16 flex flex-col items-center justify-center text-center">
          <h3 class="text-2xl font-mirage text-primary mb-4">
            Schedule a Joint Replacement or Second-Opinion Evaluation
          </h3>
          <p class="text-gray-600 text-sm mb-6 max-w-xl">
            Bring your standing knee or hip X-rays for an objective clinical assessment in Bandra West or Santacruz West, Mumbai.
          </p>
          <UiButton to="/contact" variant="primary" size="lg">
            Schedule Consultation
          </UiButton>
        </div>
      </section>
    </div>
  </main>
</template>
