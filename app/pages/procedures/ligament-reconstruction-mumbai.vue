<script setup lang="ts">
import { useHead } from "#imports";

useHead({
  title:
    "ACL & Ligament Reconstruction Surgery in Mumbai, Bandra | Dr. Nihar Modi",
  meta: [
    {
      name: "description",
      content:
        "Evidence-based arthroscopic ACL, PCL, MCL & multi-ligament tear treatment in Mumbai & Bandra by Dr. Nihar Modi. Anatomical autograft reconstruction, LET augmentation & criteria-based sports rehab.",
    },
  ],
});

const faqs = [
  {
    q: "Does every ACL or knee ligament tear require reconstruction surgery?",
    a: "No. Isolated Grade 1–2 MCL sprains and many isolated PCL injuries heal reliably with structured bracing and physiotherapy. Complete ACL tears in low-demand sedentary individuals without pivoting instability can sometimes be managed non-operatively, whereas active adults and athletes who experience giving way or wish to return to cutting sports typically benefit from anatomical ACL reconstruction to protect the menisci and cartilage.",
  },
  {
    q: "Which graft is chosen for ACL reconstruction in Mumbai?",
    a: "Graft selection (hamstring tendon, quadriceps tendon, or bone-patellar tendon-bone autograft) is individualized based on your age, sport, bone anatomy, and occupational habits such as frequent kneeling. Autografts from your own body carry zero rejection risk and are the clinical standard for primary reconstructions.",
  },
  {
    q: "What is Lateral Extra-Articular Tenodesis (LET) and when is it added?",
    a: "LET is a supplementary outer-knee stabilizing band sometimes added alongside intra-articular ACL reconstruction in high-risk young pivoting athletes (football, basketball, kabaddi), patients with high-grade pivot shift, generalized hyperlaxity, or revision surgeries. Randomized trials (STABILITY study) show LET reduces graft re-tear risk in high-risk cohorts.",
  },
  {
    q: "How long does it take to walk and return to sport after ACL surgery?",
    a: "Most patients stand and walk with crutches and a hinged brace on the day of or day after keyhole surgery, transitioning off crutches over 2 to 4 weeks depending on whether meniscal repair was performed. Straight-line jogging typically starts around 3 to 4 months, while unrestricted pivoting sports require 9 to 12 months plus passing objective >90% limb-symmetry strength and hop tests.",
  },
  {
    q: "Where does Dr. Nihar Modi perform ligament reconstruction surgery in Mumbai?",
    a: "Keyhole ligament reconstructions are performed at accredited tertiary hospitals including Holy Family Hospital (Bandra West), Lilavati Hospital (Bandra Reclamation), S. L. Raheja Hospital (Mahim), and Apollo Spectra Hospitals (Santacruz West & Tardeo).",
  },
];

useSchemaOrg([
  defineWebPage({
    name: "ACL & Ligament Reconstruction Surgery in Mumbai | Dr. Nihar Modi",
    description:
      "Arthroscopic ACL, PCL, MCL, PLC, and ankle ligament reconstruction in Bandra and Mumbai by Dr. Nihar Modi.",
  }),
  {
    "@type": "MedicalProcedure",
    name: "Arthroscopic Ligament Reconstruction",
    procedureType: "SurgicalProcedure",
    bodyLocation: "Knee and Ankle Ligaments (ACL, PCL, MCL, PLC, ATFL)",
    howPerformed:
      "Minimally invasive arthroscopic (keyhole) anatomical ligament reconstruction using customized autografts (hamstring, quadriceps, or BPTB) and cortical/interference fixation.",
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
      title="Ligament Reconstruction in Mumbai"
      :breadcrumbs="[
        { name: 'Home', path: '/' },
        { name: 'Procedures', path: '/procedures' },
        {
          name: 'Ligament Reconstruction',
          path: '/procedures/ligament-reconstruction-mumbai',
        },
      ]"
    />

    <div class="bg-white min-h-screen pb-20 md:pb-32 pt-12 md:pt-20">
      <section class="container mx-auto px-6 max-w-4xl">
        <div class="inline-flex items-center gap-2 mb-4">
          <span class="w-8 h-[2px] bg-secondary"></span>
          <span class="text-xs font-bold tracking-widest text-secondary uppercase">
            Keyhole Sports Surgery • Bandra &amp; Mumbai
          </span>
        </div>

        <h2 class="text-3xl md:text-5xl font-mirage text-primary mb-6 leading-tight">
          Anatomical ACL, PCL &amp; Multi-Ligament Reconstruction
        </h2>

        <div class="prose prose-lg max-w-none text-gray-600 space-y-6">
          <p>
            Ligaments are tough, collagenous bands that stabilize your joints under high-speed cutting, pivoting, and landing forces. When a major intra-articular ligament such as the
            <NuxtLink to="/blog/acl-tear-symptoms-diagnosis-treatment" class="text-secondary font-semibold hover:underline">Anterior Cruciate Ligament (ACL)</NuxtLink>
            ruptures completely inside the synovial fluid environment of the knee, its ends retract and lack the blood-clot bridge needed to heal back to full tension on their own [1]. Without mechanical stability, every pivoting step risks secondary tearing of the meniscus and articular cartilage [2].
          </p>
          <p>
            <strong>Dr. Nihar Modi</strong>, <NuxtLink to="/orthopedic-surgeon-bandra" class="text-secondary font-semibold hover:underline">Orthopedic &amp; Sports Surgeon in Bandra, Mumbai</NuxtLink> (M.S. Ortho, D.N.B., MRCS England, AOA Sports Fellowship Sydney), performs minimally invasive <strong>arthroscopic (keyhole) ligament reconstruction</strong> tailored to preserve native menisci, restore rotational stability, and guide athletes safely back to sport.
          </p>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Ligament Injuries Evaluated &amp; Treated
          </h2>
          <ul class="list-disc pl-6 space-y-3">
            <li>
              <strong>ACL (Anterior Cruciate Ligament) Tears:</strong> The most frequent pivoting sports injury in football, cricket, basketball, and badminton. Anatomical single-bundle keyhole reconstruction restores forward and rotational knee stability [1, 3].
            </li>
            <li>
              <strong>PCL (Posterior Cruciate Ligament) Tears:</strong> Often sustained during dashboard impacts or falls onto a bent knee. Isolated Grade 1–2 PCL injuries are frequently treated non-operatively with dynamic bracing, while Grade 3 or combined injuries require arthroscopic reconstruction [4].
            </li>
            <li>
              <strong>MCL &amp; LCL (Collateral Ligament) Injuries:</strong> Most isolated MCL sprains heal reliably without surgery in a hinged brace; complete avulsions or chronic medial/lateral laxity are repaired or reconstructed anatomically.
            </li>
            <li>
              <strong>Posterolateral Corner (PLC) &amp; Multi-Ligament Knee Injuries:</strong> High-energy injuries involving two or more torn ligaments, requiring staged neurovascular screening and simultaneous anatomic multi-ligament reconstruction [4].
            </li>
            <li>
              <strong>Chronic Lateral Ankle Ligaments (ATFL / CFL):</strong> Anatomic Broström-Gould repair for <NuxtLink to="/blog/chronic-ankle-instability-after-repeated-sprains" class="text-secondary font-semibold hover:underline">repeated ankle sprains and instability</NuxtLink>.
            </li>
          </ul>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Surgical Approach &amp; Graft Selection
          </h2>
          <p>
            Modern arthroscopic ACL surgery places bone tunnels precisely within the native anatomical footprints on the femur and tibia using independent transportal or outside-in drilling—avoiding older vertical tunnel placements that left patients with persistent rotational instability [3]. Read our complete
            <NuxtLink to="/blog/acl-reconstruction-surgery-step-by-step" class="text-secondary font-semibold hover:underline">step-by-step ACL reconstruction surgical walkthrough</NuxtLink>.
          </p>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-5 my-6 not-prose">
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">Hamstring Tendon Autograft</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Harvested through a small 3 cm incision below the knee; preserves the front-of-knee extensor mechanism (minimal kneeling pain) and suits a wide spectrum of recreational and competitive athletes [1].
              </p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">Quadriceps or BPTB Autograft</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Bone-Patellar Tendon-Bone (BPTB) offers rapid bone-to-bone tunnel healing for high-contact athletes; Quadriceps Tendon autograft provides a thick, robust collagen diameter with low anterior knee morbidity [3].
              </p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">Lateral Extra-Articular Tenodesis (LET)</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Added in select high-risk young pivoting athletes, high-grade pivot shift, or revision ACL reconstructions—demonstrated in the randomized STABILITY trial to reduce graft failure rates [5].
              </p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
              <h3 class="font-bold text-lg text-primary mb-2">Concomitant Meniscus &amp; Cartilage Saving</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Every arthroscopy prioritizes <NuxtLink to="/blog/meniscus-repair-vs-removal" class="text-secondary font-semibold hover:underline">meniscal repair over removal</NuxtLink> and biological <NuxtLink to="/procedures/cartilage-restoration-mumbai" class="text-secondary font-semibold hover:underline">cartilage preservation</NuxtLink> in the same keyhole setting [2].
              </p>
            </div>
          </div>

          <h2 class="text-2xl font-bold text-gray-800 mt-10 mb-4">
            Criteria-Based Rehabilitation &amp; Return to Sport
          </h2>
          <p>
            Recovery after ligament tear treatment in Mumbai follows biological healing milestones rather than guesswork (explored further in our <NuxtLink to="/blog/post-surgery-rehab-timeline-knee" class="text-secondary font-semibold hover:underline">post-surgery knee rehab timeline</NuxtLink>):
          </p>
          <ul class="list-disc pl-6 space-y-2">
            <li>
              <strong>Weeks 0 – 4 (Protection &amp; Extension):</strong> Swelling control, achieving full straight-knee extension (0°), quadriceps isometric firing, and crutch-assisted walking.
            </li>
            <li>
              <strong>Weeks 5 – 12 (Strength &amp; Gait):</strong> Closed-chain strengthening (squats, leg press, step-downs), stationary cycling, and single-leg proprioceptive balance.
            </li>
            <li>
              <strong>Months 3 – 6 (Running &amp; Neuromuscular Control):</strong> Straight-line jogging once quadriceps symmetry exceeds 75–80%, progressing to controlled deceleration and agility drills.
            </li>
            <li>
              <strong>Months 9 – 12+ (Objective Clearance):</strong> Return to unrestricted pivoting sport only after achieving &gt;90% Limb Symmetry Index (LSI) on strength and hop testing, clean landing mechanics, and psychological readiness [6].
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
                Kaeding CC, Pedroza AD, Reinke EK, Huston LJ; MOON Consortium, Spindler KP. Risk factors and predictors of subsequent ACL injury in either knee after ACL reconstruction. <em>Am J Sports Med</em>. 2015;43(7):1583-1590.
              </li>
              <li>
                Beaufils P, Pujol N. Management of traumatic meniscal tear and degenerative meniscal lesions. Save the meniscus. <em>Orthop Traumatol Surg Res</em>. 2017;103(8S):S237-S244.
              </li>
              <li>
                Musahl V, Karlsson J. Anterior cruciate ligament tear. <em>N Engl J Med</em>. 2019;380(24):2341-2348.
              </li>
              <li>
                LaPrade RF, Chahla J, DePhillipo NN, et al. Single-stage multiple-ligament knee reconstructions for sports-related injuries: outcomes in 194 patients. <em>Am J Sports Med</em>. 2019;47(11):2563-2571.
              </li>
              <li>
                Getgood AMJ, Bryant DM, Litchfield R, et al; STABILITY Study Group. Lateral extra-articular tenodesis reduces failure of hamstring tendon autograft anterior cruciate ligament reconstruction. <em>Am J Sports Med</em>. 2020;48(2):285-297.
              </li>
              <li>
                Grindem H, Snyder-Mackler L, Moksnes H, Engebretsen L, Risberg MA. Simple decision rules can reduce reinjury risk by 84% after ACL reconstruction: the Delaware-Oslo ACL cohort study. <em>Br J Sports Med</em>. 2016;50(13):804-808.
              </li>
            </ol>
          </div>
        </div>

        <div class="mt-12 bg-gray-50 p-8 rounded-2xl border border-gray-100">
          <h3 class="text-2xl font-bold text-gray-800 mb-6">Explore Related Procedures &amp; Guides</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <NuxtLink to="/procedures/knee-surgery" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Comprehensive Knee Surgery</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/procedures/cartilage-restoration-mumbai" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Cartilage Restoration &amp; Preservation</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/procedures/revision-complex-sports-surgery" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Revision &amp; Complex Sports Surgery</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
            <NuxtLink to="/orthopedic-surgeon-bandra" class="flex items-center p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 text-primary font-medium group">
              <span class="flex-grow">Orthopedic &amp; Sports Surgeon in Bandra</span>
              <span class="text-gray-400 group-hover:text-primary transition-colors">→</span>
            </NuxtLink>
          </div>
        </div>

        <div class="mt-16 flex flex-col items-center justify-center text-center">
          <h3 class="text-2xl font-mirage text-primary mb-4">
            Consult for an ACL or Knee Ligament MRI Review in Mumbai
          </h3>
          <p class="text-gray-600 text-sm mb-6 max-w-xl">
            Schedule an in-person clinical evaluation in Bandra West or Santacruz West to review your MRI scan and individualized recovery plan.
          </p>
          <UiButton to="/contact" variant="primary" size="lg">
            Book Ligament Consultation
          </UiButton>
        </div>
      </section>
    </div>
  </main>
</template>
