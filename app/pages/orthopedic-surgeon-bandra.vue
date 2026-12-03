<script setup lang="ts">
import { useHead } from '#imports'

useHead({
  title: 'Orthopedic & Sports Surgeon in Bandra West & East | Dr. Nihar Modi',
  meta: [
    {
      name: 'description',
      content:
        'Consult Dr. Nihar Modi, specialist Orthopedic (Orthopaedic) & Sports Surgeon serving Bandra West, Bandra East (BKC), Khar & Santacruz. Arthroscopy, ACL repair, shoulder surgery & joint preservation at Holy Family & Lilavati Hospital. Call +91 98330 66702.',
    },
    {
      property: 'og:title',
      content: 'Orthopedic & Sports Surgeon in Bandra, Mumbai | Dr. Nihar Modi',
    },
    {
      property: 'og:description',
      content:
        'Evidence-based orthopedic and sports injury care in Bandra, Mumbai. International fellowships (Australia, USA), MRCS (England), and surgical privileges at Holy Family & Lilavati Hospital.',
    },
  ],
})

const clinicalSpecialties = [
  {
    title: 'Knee Arthroscopy & Ligament Surgery',
    subtitle: 'ACL, PCL, Meniscus & Cartilage Preservation',
    description:
      'Minimally invasive keyhole knee surgery focused on preserving native joint biology—including anatomical ACL reconstruction, meniscal root and ramp repair, and biological cartilage restoration.',
    link: '/procedures/knee-surgery',
    linkText: 'Explore Knee Procedures',
  },
  {
    title: 'Shoulder Arthroscopy & Instability Care',
    subtitle: 'Rotator Cuff, Bankart, SLAP & Frozen Shoulder',
    description:
      'Comprehensive diagnosis and arthroscopic repair for overhead athletes and active adults suffering from rotator cuff tears, recurrent shoulder dislocations, and labral injuries.',
    link: '/procedures/shoulder-surgery',
    linkText: 'Explore Shoulder Procedures',
  },
  {
    title: 'Sports Medicine & Overuse Injuries',
    subtitle: 'Hip FAI, Ankle, Achilles & Elbow Care',
    description:
      'Targeted non-surgical rehabilitation, biomechanical load management, and surgical solutions for runners, footballers, racquet-sport players, and weekend warriors across Mumbai.',
    link: '/conditions/sports-injuries',
    linkText: 'Explore Sports Injury Care',
  },
  {
    title: 'Joint Preservation & Replacement',
    subtitle: 'Osteotomy, Partial & Total Joint Arthroplasty',
    description:
      'Stepwise management of knee and hip arthritis—prioritizing joint realignment and preservation first, and utilizing precision joint replacement when structural resurfacing is indicated.',
    link: '/procedures/joint-replacement-surgery-mumbai',
    linkText: 'Explore Joint Replacement',
  },
]

const selectionCriteria = [
  {
    number: '01',
    title: 'Sub-Specialty Fellowship Training',
    detail:
      'Modern orthopedics is highly specialized. For ligament, tendon, or joint injuries, verify dedicated international fellowship training in Arthroscopy, Sports Medicine, and Joint Preservation alongside core MS / DNB and MRCS qualifications.',
  },
  {
    number: '02',
    title: 'Joint-Preservation-First Philosophy',
    detail:
      'Surgery should never be the default first step. Look for an orthopedic specialist who exhausts structured physiotherapy, biomechanical correction, and conservative care before recommending surgical intervention.',
  },
  {
    number: '03',
    title: 'Accredited Tertiary Hospital Infrastructure in Bandra',
    detail:
      'Safe surgical outcomes depend on high-definition arthroscopy towers, strict laminar-flow infection control, and multidisciplinary ICU/anesthesia teams at accredited Bandra hospitals such as Holy Family Hospital and Lilavati Hospital.',
  },
  {
    number: '04',
    title: 'Transparent MRI Review & Shared Decision-Making',
    detail:
      'An effective consultation involves walking you through your actual X-ray or MRI scans slice-by-slice, explaining the anatomical grade of your injury, and outlining realistic recovery milestones.',
  },
  {
    number: '05',
    title: 'Criteria-Based Rehabilitation & Return-to-Play',
    detail:
      'Surgical repair is only half the journey. Ensure your surgeon follows objective strength, symmetry, and neuromuscular milestones—rather than arbitrary calendar dates—to clear you safely for daily life or sport.',
  },
]

const bandraLocations = [
  {
    name: 'Holy Family Hospital & Medical Research Center',
    area: 'St. Andrew’s Road, Bandra West (400050)',
    role: 'Inpatient & Day-Care Arthroscopy, Trauma & Joint Reconstruction',
    landmarks: 'Accessible from Hill Road, Pali Hill, Carter Road & Turner Road',
    mapUrl: 'https://maps.google.com/?q=Holy+Family+Hospital+Bandra+West+Mumbai',
  },
  {
    name: 'Lilavati Hospital & Research Centre',
    area: 'Bandra Reclamation, Bandra West (400050)',
    role: 'Tertiary Surgical Care, Complex Sports & Joint Procedures',
    landmarks: 'Near Bandra-Worli Sea Link, Kalanagar & Bandra East (BKC)',
    mapUrl: 'https://maps.google.com/?q=Lilavati+Hospital+Bandra+West+Mumbai',
  },
  {
    name: 'Primary Outpatient Clinic (Santacruz / Khar Corridor)',
    area: 'Santacruz West & Khar West (400054 / 400052)',
    role: 'Detailed OPD Consultations, Clinical Testing & MRI Reviews',
    landmarks: '10–12 mins from Linking Road, SV Road & Bandra Railway Station',
    mapUrl: 'https://www.google.com/maps/place/Dr.+Nihar+Modi/@19.0556717,72.8321864,17z/data=!3m1!4b1!4m6!3m5!1s0x3be7c90040600f91:0x16abcd80ff8ae9f8!8m2!3d19.0556717!4d72.8321864!16s%2Fg%2F11whdlthql',
  },
  {
    name: 'S. L. Raheja Hospital (A Fortis Associate)',
    area: 'Raheja Rugnalaya Marg, Mahim West (400016)',
    role: 'Comprehensive Sports Orthopedics & Joint Arthroplasty',
    landmarks: '5–8 mins south of Bandra Reclamation & Bandra East / BKC',
    mapUrl: 'https://maps.google.com/?q=SL+Raheja+Hospital+Mahim+Mumbai',
  },
]

const faqs = [
  {
    q: 'Where can patients in Bandra West and Bandra East consult Dr. Nihar Modi?',
    a: 'Patients residing or working in Bandra West (Pali Hill, Carter Road, Linking Road, Hill Road) and Bandra East / BKC can book outpatient consultations and MRI evaluations at the Santacruz West / Khar OPD corridor, while surgical and inpatient procedures are performed directly in Bandra West at Holy Family Hospital (St. Andrew’s Road), Lilavati Hospital (Bandra Reclamation), and nearby S. L. Raheja Hospital (Mahim).',
  },
  {
    q: 'Does seeing an orthopedic surgeon mean I will definitely need surgery?',
    a: 'No. Over 70% of musculoskeletal and sports-related complaints—including early knee osteoarthritis, partial tendon sprains, frozen shoulder, and runner’s knee—are successfully managed without surgery using targeted physiotherapy, load modification, and evidence-based conservative protocols. Surgery is advised strictly when structural stability cannot be restored non-operatively.',
  },
  {
    q: 'What is the difference between an Orthopedic Surgeon and a Sports Orthopedic Specialist?',
    a: 'While general orthopedic training covers fractures, spine, and age-related joint wear, a fellowship-trained Sports & Arthroscopy Surgeon focuses specifically on minimally invasive keyhole reconstruction of ligaments (ACL, PCL, labrum), tendons (rotator cuff, Achilles), and cartilage preservation—helping active individuals of all ages return to pain-free movement.',
  },
  {
    q: 'What should I bring to my first orthopedic consultation?',
    a: 'Please bring any previous X-rays, MRI films or CD/DICOM links, blood reports, and a list of current medications. Wearing comfortable clothing (such as shorts for knee assessments or a loose t-shirt for shoulder exams) helps allow an accurate hands-on clinical examination.',
  },
  {
    q: 'How can I schedule an appointment or urgent sports injury evaluation in Bandra?',
    a: 'You can schedule a consultation directly by calling or messaging +91 98330 66702 on WhatsApp, or by submitting your preferred time through our online contact page. Acute sports injuries such as suspected ACL pops, locked knees, or shoulder dislocations are prioritized for prompt clinical review.',
  },
]

useSchemaOrg([
  defineWebPage({
    name: 'Orthopedic & Sports Surgeon in Bandra West & East | Dr. Nihar Modi',
    description:
      'Specialist orthopedic and sports surgery care in Bandra West, Bandra East (BKC), Khar, and Santacruz, Mumbai by Dr. Nihar Modi.',
  }),
  {
    '@type': 'Physician',
    '@id': 'https://drniharmodi.com/orthopedic-surgeon-bandra#physician',
    name: 'Dr. Nihar Modi',
    jobTitle: 'Orthopedic and Sports Surgeon',
    description:
      'Dr. Nihar Modi (M.S. Ortho, D.N.B. Ortho, MRCS England, FIFA Diploma, AOA Fellowship Australia) is an Orthopedic and Sports Surgeon serving Bandra West, Bandra East, Khar, and Santacruz, Mumbai.',
    url: 'https://drniharmodi.com/orthopedic-surgeon-bandra',
    telephone: '+91 98330 66702',
    image: 'https://drniharmodi.com/about-dr-nihar-modi.webp',
    medicalSpecialty: [
      'Orthopedic Surgery',
      'Sports Medicine',
      'Arthroscopic Surgery',
      'Joint Replacement Surgery',
    ],
    areaServed: [
      { '@type': 'Neighborhood', name: 'Bandra West', postalCode: '400050' },
      { '@type': 'Neighborhood', name: 'Bandra East', postalCode: '400051' },
      { '@type': 'Neighborhood', name: 'Bandra Kurla Complex (BKC)', postalCode: '400051' },
      { '@type': 'Neighborhood', name: 'Khar West', postalCode: '400052' },
      { '@type': 'Neighborhood', name: 'Santacruz West', postalCode: '400054' },
    ],
    hospitalAffiliation: [
      {
        '@type': 'Hospital',
        name: 'Holy Family Hospital & Medical Research Center',
        address: {
          '@type': 'PostalAddress',
          streetAddress: "St. Andrew's Road, Bandra West",
          addressLocality: 'Mumbai',
          postalCode: '400050',
          addressCountry: 'IN',
        },
      },
      {
        '@type': 'Hospital',
        name: 'Lilavati Hospital & Research Centre',
        address: {
          '@type': 'PostalAddress',
          streetAddress: 'A-791, Bandra Reclamation, Bandra West',
          addressLocality: 'Mumbai',
          postalCode: '400050',
          addressCountry: 'IN',
        },
      },
      {
        '@type': 'Hospital',
        name: 'S. L. Raheja Hospital',
        address: {
          '@type': 'PostalAddress',
          streetAddress: 'Raheja Rugnalaya Marg, Mahim West',
          addressLocality: 'Mumbai',
          postalCode: '400016',
          addressCountry: 'IN',
        },
      },
    ],
  },
  ...faqs.map((item) =>
    defineQuestion({
      name: item.q,
      acceptedAnswer: item.a,
    }),
  ),
])
</script>

<template>
  <main>
    <PageHeader
      title="Orthopedic & Sports Surgeon in Bandra"
      :breadcrumbs="[
        { name: 'Home', path: '/' },
        { name: 'Orthopedic Surgeon in Bandra', path: '/orthopedic-surgeon-bandra' },
      ]"
    />

    <!-- Intro & Clinical Credentials Overview -->
    <section class="py-16 md:py-24 bg-white">
      <div class="container mx-auto px-6 max-w-6xl">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2">
              <span class="w-8 h-[2px] bg-secondary"></span>
              <span class="text-xs font-bold tracking-widest text-secondary uppercase">
                Bandra West • Bandra East (BKC) • Khar • Santacruz
              </span>
            </div>

            <h2 class="text-3xl sm:text-4xl lg:text-5xl font-mirage text-gray-900 leading-[1.15]">
              Evidence-Based <span class="text-primary italic font-light">Orthopedic &amp; Sports Surgery</span> Care in Bandra, Mumbai
            </h2>

            <p class="text-base sm:text-lg text-gray-600 leading-relaxed">
              Whether you have sustained an acute knee or shoulder injury on the field, are dealing with persistent tendon pain from running along Carter Road, or are seeking an objective second opinion on an MRI scan, accurate diagnosis is the foundation of lasting recovery.
            </p>

            <p class="text-base sm:text-lg text-gray-600 leading-relaxed">
              <strong>Dr. Nihar Modi</strong> is a fellowship-trained <strong>Orthopedic (Orthopaedic) and Sports Surgeon</strong> consulting and operating across Bandra West and the Western Suburbs of Mumbai. Combining Indian postgraduate surgical training (<strong>M.S. Orthopaedics — 5th Rank in Maharashtra, D.N.B., M.N.A.M.S.</strong>) with international credentials—including <strong>MRCS (Royal College of Surgeons, England)</strong>, the <strong>FIFA Diploma in Football Medicine</strong>, and sub-specialty clinical fellowships in <strong>Sydney (AOA Accredited, Australia)</strong> and <strong>Florida (USA)</strong>—his practice prioritizes native joint preservation, keyhole arthroscopy, and structured functional rehabilitation.
            </p>

            <div class="flex flex-wrap gap-4 pt-2">
              <UiButton to="/contact" variant="primary" size="lg">
                Book Consultation
              </UiButton>
              <a
                href="https://wa.me/919833066702"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full border border-slate-200 bg-slate-50 hover:bg-slate-100 text-gray-800 font-medium text-sm transition-all"
              >
                <span>WhatsApp +91 98330 66702</span>
              </a>
            </div>
          </div>

          <!-- Right Credential Summary Card -->
          <div class="lg:col-span-5 bg-slate-50 rounded-3xl p-7 sm:p-9 border border-slate-200/80 shadow-xs">
            <h3 class="text-xl font-mirage text-primary mb-5 pb-4 border-b border-slate-200">
              Verified Qualifications &amp; Registrations
            </h3>
            <ul class="space-y-4 text-sm text-gray-700">
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-secondary mt-2 shrink-0"></span>
                <div>
                  <strong class="block text-gray-900">MMC Registration No. 2019/04/2851</strong>
                  <span class="text-gray-500">Maharashtra Medical Council Registered Specialist</span>
                </div>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-secondary mt-2 shrink-0"></span>
                <div>
                  <strong class="block text-gray-900">AOA Accredited Fellowship (Sydney, Australia)</strong>
                  <span class="text-gray-500">Shoulder, Elbow &amp; Knee Sports Medicine, Arthroscopy &amp; Arthroplasty</span>
                </div>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-secondary mt-2 shrink-0"></span>
                <div>
                  <strong class="block text-gray-900">Paediatric Sports &amp; Trauma Observership (Florida, USA)</strong>
                  <span class="text-gray-500">Ascension Sacred Heart Hospital, Pensacola</span>
                </div>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-secondary mt-2 shrink-0"></span>
                <div>
                  <strong class="block text-gray-900">MRCS (England) &amp; FIFA Diploma</strong>
                  <span class="text-gray-500">Royal College of Surgeons of England &amp; FIFA Football Medicine</span>
                </div>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-secondary mt-2 shrink-0"></span>
                <div>
                  <strong class="block text-gray-900">M.S. Ortho (JJ Hospital) &amp; D.N.B. Ortho</strong>
                  <span class="text-gray-500">Grant Govt. Medical College &amp; Sir J.J. Group of Hospitals, Mumbai</span>
                </div>
              </li>
            </ul>
            <div class="mt-6 pt-5 border-t border-slate-200 flex items-center justify-between text-xs text-gray-500">
              <span>Peer-Reviewed Academic Profile:</span>
              <a
                href="https://www.researchgate.net/profile/Nihar-Modi-3"
                target="_blank"
                rel="noopener noreferrer"
                class="text-secondary font-semibold hover:underline"
              >
                View ResearchGate →
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Orthopedic & Sports Specialties -->
    <section class="py-16 md:py-24 bg-slate-50 border-y border-slate-200/70">
      <div class="container mx-auto px-6 max-w-6xl">
        <div class="max-w-3xl mb-12">
          <span class="inline-block bg-primary/10 text-primary text-xs font-bold px-3 py-1 rounded-full tracking-wider uppercase mb-3">
            Clinical Scope
          </span>
          <h2 class="text-3xl md:text-4xl font-mirage text-gray-900 mb-4">
            Specialized Joint, Ligament &amp; Sports Injury Treatments
          </h2>
          <p class="text-gray-600 leading-relaxed">
            Comprehensive evaluation and surgical/non-surgical care tailored for athletes, working professionals in BKC and Bandra, and older adults seeking pain-free mobility.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div
            v-for="item in clinicalSpecialties"
            :key="item.title"
            class="bg-white rounded-2xl p-7 border border-slate-200/80 shadow-2xs hover:shadow-md transition-all flex flex-col"
          >
            <span class="text-xs font-semibold uppercase tracking-wider text-secondary mb-2">
              {{ item.subtitle }}
            </span>
            <h3 class="text-xl font-bold text-primary mb-3">
              {{ item.title }}
            </h3>
            <p class="text-gray-600 text-sm sm:text-base leading-relaxed mb-6 flex-grow">
              {{ item.description }}
            </p>
            <NuxtLink
              :to="item.link"
              class="text-secondary font-semibold text-sm inline-flex items-center gap-1.5 hover:gap-2.5 transition-all"
            >
              {{ item.linkText }}
              <span aria-hidden="true">→</span>
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- Patient Decision Guide (Captures evaluation/comparison search intent ethically) -->
    <section class="py-16 md:py-24 bg-white">
      <div class="container mx-auto px-6 max-w-5xl">
        <div class="text-center max-w-3xl mx-auto mb-14">
          <span class="inline-block bg-secondary/10 text-secondary text-xs font-bold px-3 py-1 rounded-full tracking-wider uppercase mb-3">
            Patient Decision Guide
          </span>
          <h2 class="text-3xl md:text-4xl font-mirage text-gray-900 mb-4">
            How to Choose the Right Orthopedic &amp; Sports Surgeon in Bandra
          </h2>
          <p class="text-gray-600 leading-relaxed">
            When searching for an orthopedic specialist for knee, shoulder, or sports trauma, objective clinical credentials and treatment philosophy matter far more than marketing claims. Here are five clinical benchmarks patients should evaluate:
          </p>
        </div>

        <div class="space-y-5">
          <div
            v-for="criterion in selectionCriteria"
            :key="criterion.number"
            class="flex flex-col sm:flex-row gap-5 p-6 sm:p-7 rounded-2xl bg-slate-50 border border-slate-200/70"
          >
            <div class="text-3xl font-mirage text-secondary shrink-0">
              {{ criterion.number }}
            </div>
            <div>
              <h3 class="text-lg font-bold text-gray-900 mb-1.5">
                {{ criterion.title }}
              </h3>
              <p class="text-sm sm:text-base text-gray-600 leading-relaxed">
                {{ criterion.detail }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Bandra Hospital Affiliations & Access -->
    <section class="py-16 md:py-24 bg-primary text-white">
      <div class="container mx-auto px-6 max-w-6xl">
        <div class="max-w-3xl mb-12">
          <span class="inline-block bg-white/15 text-white text-xs font-bold px-3 py-1 rounded-full tracking-wider uppercase mb-3">
            Hospitals &amp; OPD Access
          </span>
          <h2 class="text-3xl md:text-4xl font-mirage text-white mb-4">
            Hospitals &amp; Consultation Access Around Bandra
          </h2>
          <p class="text-white/80 leading-relaxed">
            Convenient access for patients travelling from Bandra West (Pali Hill, Carter Road, Chapel Road, Linking Road), Bandra East (BKC, Kalanagar), Khar West, Santacruz West, and Mahim.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div
            v-for="loc in bandraLocations"
            :key="loc.name"
            class="bg-white/10 backdrop-blur-xs rounded-2xl p-6 sm:p-7 border border-white/15 flex flex-col justify-between"
          >
            <div>
              <span class="text-xs uppercase tracking-wider text-emerald-300 font-semibold block mb-1">
                {{ loc.area }}
              </span>
              <h3 class="text-xl font-bold text-white mb-2">
                {{ loc.name }}
              </h3>
              <p class="text-sm text-white/85 mb-3">
                {{ loc.role }}
              </p>
              <p class="text-xs text-white/65 mb-5">
                <strong>Nearby:</strong> {{ loc.landmarks }}
              </p>
            </div>
            <div>
              <a
                :href="loc.mapUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-white hover:text-emerald-300 transition-colors"
              >
                Open in Google Maps →
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Evidence-Based Reading Links -->
    <section class="py-16 md:py-20 bg-slate-50 border-b border-slate-200/70">
      <div class="container mx-auto px-6 max-w-6xl">
        <h2 class="text-2xl md:text-3xl font-mirage text-gray-900 mb-8">
          Patient Educational Guides by Dr. Nihar Modi
        </h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <NuxtLink
            to="/blog/acl-tear-symptoms-diagnosis-treatment"
            class="p-5 bg-white rounded-xl border border-slate-200 hover:border-primary/40 transition-all"
          >
            <span class="text-xs font-bold text-secondary uppercase">Knee Ligaments</span>
            <h3 class="text-base font-bold text-primary mt-1 mb-2">ACL Tears: Symptoms, Tests &amp; Surgery Options</h3>
            <span class="text-xs text-gray-500">Read clinical guide →</span>
          </NuxtLink>
          <NuxtLink
            to="/blog/frozen-shoulder-vs-rotator-cuff-tear"
            class="p-5 bg-white rounded-xl border border-slate-200 hover:border-primary/40 transition-all"
          >
            <span class="text-xs font-bold text-secondary uppercase">Shoulder Pain</span>
            <h3 class="text-base font-bold text-primary mt-1 mb-2">Frozen Shoulder vs Rotator Cuff Tear</h3>
            <span class="text-xs text-gray-500">Read clinical guide →</span>
          </NuxtLink>
          <NuxtLink
            to="/blog/meniscus-repair-vs-removal"
            class="p-5 bg-white rounded-xl border border-slate-200 hover:border-primary/40 transition-all"
          >
            <span class="text-xs font-bold text-secondary uppercase">Joint Preservation</span>
            <h3 class="text-base font-bold text-primary mt-1 mb-2">Meniscus Repair vs Removal Explained</h3>
            <span class="text-xs text-gray-500">Read clinical guide →</span>
          </NuxtLink>
          <NuxtLink
            to="/blog/preventing-overuse-injuries-weekend-warriors"
            class="p-5 bg-white rounded-xl border border-slate-200 hover:border-primary/40 transition-all"
          >
            <span class="text-xs font-bold text-secondary uppercase">Sports Science</span>
            <h3 class="text-base font-bold text-primary mt-1 mb-2">Preventing Overuse Injuries in Weekend Warriors</h3>
            <span class="text-xs text-gray-500">Read clinical guide →</span>
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Local FAQs -->
    <section class="py-16 md:py-24 bg-white">
      <div class="container mx-auto px-6 max-w-4xl">
        <div class="text-center mb-12">
          <span class="inline-block bg-primary/10 text-primary text-xs font-bold px-3 py-1 rounded-full tracking-wider uppercase mb-3">
            FAQs
          </span>
          <h2 class="text-3xl md:text-4xl font-mirage text-gray-900">
            Frequently Asked Questions
          </h2>
        </div>

        <div class="space-y-5">
          <div
            v-for="faq in faqs"
            :key="faq.q"
            class="p-6 rounded-2xl border border-slate-200/80 bg-slate-50/50"
          >
            <h3 class="text-lg font-bold text-primary mb-2">
              {{ faq.q }}
            </h3>
            <p class="text-gray-600 text-sm sm:text-base leading-relaxed">
              {{ faq.a }}
            </p>
          </div>
        </div>

        <!-- Bottom CTA -->
        <div class="mt-14 p-8 sm:p-10 rounded-3xl bg-slate-900 text-white text-center">
          <h3 class="text-2xl sm:text-3xl font-mirage mb-3">
            Schedule an Orthopedic or Sports Injury Consultation
          </h3>
          <p class="text-white/75 text-sm sm:text-base max-w-2xl mx-auto mb-7">
            For clinical assessments, second opinions on knee or shoulder MRI scans, or surgical consultations in Bandra and Santacruz West, get in touch with Dr. Nihar Modi’s clinic.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <UiButton to="/contact" variant="primary" size="lg">
              Book Appointment Online
            </UiButton>
            <a
              href="tel:+919833066702"
              class="inline-flex items-center justify-center px-6 py-3.5 rounded-full bg-white text-gray-900 font-semibold text-sm hover:bg-slate-100 transition-colors"
            >
              Call +91 98330 66702
            </a>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>
