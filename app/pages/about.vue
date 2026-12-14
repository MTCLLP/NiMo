<script setup lang="ts">
import { computed } from "vue";

useHead({
  title: "About Dr. Nihar Modi (Dr. Modi) | Orthopedic & Sports Surgeon in Bandra & Mumbai",
  meta: [
    {
      name: "description",
      content:
        "Learn about Dr. Nihar Modi (Dr. Modi), Orthopedic & Sports Surgeon in Bandra & Mumbai with international fellowships from Sydney (AOA) & USA, specializing in arthroscopy, sports injuries & joint replacement.",
    },
  ],
});

useSchemaOrg([
  definePerson({
    "@id": "https://drniharmodi.com/#physician",
    name: "Dr. Nihar Modi",
    jobTitle: "Consultant Orthopaedic & Sports Surgeon",
    url: "https://drniharmodi.com/about",
    image: "https://drniharmodi.com/about-dr-nihar-modi.webp",
    description:
      "Dr. Nihar Modi is an orthopaedic and sports surgeon in Mumbai with international fellowships from Australia (AOA) and USA, specializing in knee, shoulder, and elbow arthroscopy and joint replacement.",
    alumniOf: [
      {
        "@type": "EducationalOrganization",
        name: "Grant Medical College and Sir JJ Group of Hospitals, Mumbai",
      },
      {
        "@type": "EducationalOrganization",
        name: "Topiwala National Medical College and BYL Nair Charitable Hospital, Mumbai",
      },
      {
        "@type": "EducationalOrganization",
        name: "Royal College of Surgeons, England",
      },
    ],
    knowsAbout: [
      "ACL Reconstruction",
      "Knee Arthroscopy",
      "Meniscus Repair",
      "Rotator Cuff Repair",
      "Shoulder Arthroscopy",
      "Joint Replacement Surgery",
      "Sports Medicine",
    ],
    sameAs: [
      "https://www.linkedin.com/in/dr-nihar-modi-8702672a4/",
      "https://www.instagram.com/dr_sportho/",
      "https://www.youtube.com/@dr_sportho",
      "https://www.researchgate.net/profile/Nihar-Modi-3",
      "https://pubmed.ncbi.nlm.nih.gov/?term=Modi+N&cauthor_id=34790611",
    ],
  }),
]);

const education = [
  {
    title: "Australian Orthopaedic Association (AOA) Fellowship",
    date: "April 2026",
    desc: "Shoulder, Elbow and Knee Sports and Arthroplasty Fellowship, Orthoclinic Sydney",
  },
  {
    title: "MRCS",
    date: "March 2024",
    desc: "Royal College of Surgeons, England",
  },
  {
    title: "FIFA Diploma in Football Medicine",
    date: "February 2024",
    desc: "The Fédération Internationale de Football Association",
  },
  {
    title: "M.N.A.M.S",
    date: "October 2023",
    desc: "National Academy of Medical Sciences, India",
  },
  {
    title: "D.N.B. Orthopaedics",
    date: "May 2023",
    desc: "Delhi National Board, India",
  },
  {
    title: "M.S. Orthopaedics",
    date: "June 2019 - May 2022",
    desc: "Maharashtra University of Health Sciences, Grant Medical College and Sir JJ Group of Hospitals, Mumbai, India",
  },
  {
    title: "M.B.B.S.",
    date: "August 2013 - March 2019",
    desc: "Maharashtra University of Health Sciences, Topiwala National Medical College and BYL Nair Charitable Hospital, Mumbai, India",
  },
  {
    title: "Medical Registration",
    date: "April 2019",
    desc: "Maharashtra Medical Council (MMC) — Reg. No. 2019/04/2851",
  },
];

const fellowships = [
  {
    title:
      "Clinical Fellowship in Shoulder, Elbow and Knee Sports Medicine, Arthroscopy and Arthroplasty",
    date: "May 2025 - April 2026",
    desc: "Orthoclinic, Australian Orthopaedic Association (AOA), Sydney, New South Wales, Australia",
  },
  {
    title:
      "Clinical Observership in Paediatric Sports Injuries and Musculoskeletal Trauma",
    date: "April 2025",
    desc: "Ascension Sacred Heart Hospital, Pensacola, Florida, United States of America",
  },
  {
    title:
      "Clinical Fellowship in Arthroscopy, Sports Medicine and Shoulder Arthroplasty",
    date: "February 2024 - March 2025",
    desc: "Ace Arthroscopy Clinic, Jaslok Hospital, Saifee Hospital and Nanavati Hospital, Mumbai",
  },
  {
    title: "Senior Resident",
    date: "October 2022 - January 2024",
    desc: "Topiwala National Medical College and BYL Nair Charitable Hospital, Mumbai, India",
  },
  {
    title: "Registrar",
    date: "August 2022 - October 2022",
    desc: "KB Bandra Bhabha Municipal General Hospital, Bandra, Mumbai, India",
  },
  {
    title: "Resident",
    date: "June 2019 - May 2022",
    desc: "Grant Medical College and Sir JJ Group of Hospitals, Mumbai, India",
  },
];

const memberships = [
  "Bombay Orthopaedic Society",
  "Indian Arthroscopy Society",
];

const specialityCourses = [
  "Advanced Shoulder Surgery Lab by ConMed November 2025, held at Macquarie Universtiy Cadaver Lab, Sydney, Australia",
  "Advanced Knee Arthroscopy Course by Arthrex June 2024, held at Arthrolab (Ramaiah Advanced Learning Centre), Bangalore",
  "Basic Shoulder Arthroscopy Course by Arthrex in March 2024, held at Arthrolab (Ramaiah Advanced Learning Centre), Bangalore",
  "Basic Arthroscopy Course organised by Bombay Orthopaedic Society (BOS) in August 2023, held at Dr. DY Patil Medical College, Navi Mumbai",
  "“Core skills in Knee Replacement Surgery” accredited by Royal College of Surgeons of England, London, held at Dinanath Mangeshkar Hospital, Pune, in July 2023",
  "AO Trauma Course: Advanced Course (Pune, 2024), Blended Course (Amritsar, 2023), Introduction Seminar (Mumbai, 2019)",
  "Advanced Trauma Life Support (ATLS) course held at Topiwala National Medical College and BYL Nair Charitable Hospital, Mumbai, India, in March 2023",
  "Club foot/ Vertical Talus Correction Course held at 42nd SICOT Orthopaedic World Congress, Kuala Lumpur, Malaysia, in September 2022",
  "KEM Post Graduate Training Course (Orthopaedics) held at Seth GS Medical College and KEM Hospital, Mumbai, India, in April 2022",
  "LTMGH Advanced Fracture Fixation Course held at Lokmanya Tilak Municipal Medical College and Hospital, Mumbai, India in September 2021",
  "Osteotomies Around the Paediatric and Adolescent Hip (Basic) course organised by Bombay Orthopaedic Society in August 2021",
  "Basic Course in Biomedical Research (Indian Council of Medical Research and National Institute of Epidemiology) in June 2020",
  "Principles of Plaster Casting Techniques course organised by Pune Orthopaedic Society held at Deenanath Mangeshkar Hospital, Pune, in August 2019",
];

const awards = [
  {
    title: "Vice Chancellor’s Certificate of Merit in Orthopaedics",
    desc: "For securing 5th rank in Maharashtra State in the MS Orthopaedics examinations (2022), awarded by the Maharashtra University of Health Sciences (MUHS), India",
  },
  {
    title: "Best Poster",
    desc: "In the Most Interesting Case Podium Presentation Category at WIROC 2022, Mumbai - Subacute Bacterial Infection Mimicking a Slipped Capital Femoral Epiphysis in an Obese Adolescent Male",
  },
  {
    title: "Dr. A.S Paranjpe intercollegiate Pharmacology Quiz 2015 winner",
    desc: "Held at Seth GS Medical College and KEM Hospital, Mumbai, India",
  },
  {
    title: "Scholarship Award in Medicine",
    desc: "From the J.R.D. Tata Trust - 2014, 2016 and 2017",
  },
];

const researchThesis =
  "A descriptive study to assess the outcomes of femoral supracondylar focal dome osteotomy for frontal plane knee deformities in children and young adults in a tertiary care hospital";

const publishedArticles = [
  "International Journal of Surgery Case Reports (Nov 2026) - Spinoglenoid paralabral cyst causing isolated infraspinatus weakness: importance of precise localization and arthroscopic management - a case report (Modi N, Herald J. PMID: 43005788).",
  "International Journal of Research in Orthopaedics (Jan 2026) - From fracture to function: a Baird and Jackson score-based evaluation of bimalleolar ankle injuries.",
  "Journal of Orthopaedic Case Reports (Sep 2025) - Finding the Optimal Balance – Isolated Posterolateral Corner Reconstruction with Allograft Tendon in a Combined Posterolateral Corner-Posterior Cruciate Ligament Injury: A Case Report.",
  "Journal of Clinical Orthopaedics and Trauma (Aug 2025) - Single-incision anatomic technique yields good outcomes in acute and chronic distal biceps avulsions alike.",
  "Indian Journal of Orthopaedics (May 2025) - A Novel Technique of Femoral Supracondylar Focal Dome Osteotomy for Correction of Frontal Plane Knee Deformities in Children and Young Adults.",
  "Journal of Orthpaedic Case Reports (May 2025) - Management of Chronic Achilles Tendon Rupture with Tibialis Anterior Allograft: A 2-Year Follow-up Study.",
];

const presentations = [
  "Delivered a talk on “Positioning in Shoulder Arthroscopy” as teaching faculty at Basic Arthroscopy Course (BOS) in July 2024",
  "BOS Clinical Meets (Topiwala National Medical College 2023, KB Bandra Bhabha Hospital 2022)",
  "Poster presentation at WIROC 2022 – Smashed up elbow in a paediatric child",
  "Paper and Poster presentation at SICOT World Congress 2022 held in Kuala Lampur, Malaysia",
  "Poster presentation at NMOACON 2022 conducted by Navi Mumbai Orthopaedic Association",
  "Paper and Poster presentation at WIROC (Western India Regional Orthopaedic Conference) 2022",
  "Paper and Poster presentation at IOACON 2021 (Indian Orthopaedic Association Conference)",
];

const hobbies = [
  "Outside of the hospital, you’ll probably find me with the guitar, at a gym or playing a sport. Be it football, badminton, cricket, lawn tennis or swimming, I’m always up for a game and give it my best. Throughout my MBBS, I was the captain of the football college team. Recently, I have started pushing myself into newer areas such as skateboarding, which has been fun. I also enjoy running marathons and have completed 12 marathons as a semi-professional runner and I plan for that number to grow.",
  "Music is another go-to hobby of mine; I am a part of an amateur doctor’s band – Tachychordia and have been their lead guitarist for 8 years counting.",
];
</script>

<template>
  <main>
    <PageHeader
      title="Dr. Nihar Modi"
      subtitle="Reg. No. MMC 2019/04/2851 | M. S. Ortho | D.N.B. Ortho | MRCS (England) | Diploma in Football Medicine (FIFA) | Fellowship in Shoulder, Elbow & Knee Sports injuries, Arthroscopy and Arthroplasty (Australia, USA)"
      :breadcrumbs="[
        { name: 'Home', path: '/' },
        { name: 'About', path: '/about' },
      ]"
    />
    <IntroductionSection />

    <!-- New SEO Section -->
    <section class="bg-primary/5 py-16">
      <div class="container mx-auto px-6 max-w-4xl text-center">
        <h2 class="text-3xl md:text-4xl font-mirage text-primary mb-6">
          Why Choose Dr. Nihar Modi for Sports Injuries in Mumbai?
        </h2>
        <p class="text-gray-600 leading-relaxed mb-6">
          As a highly qualified <strong>Sports Orthopaedic Surgeon</strong> in
          Mumbai, Dr. Nihar Modi brings international expertise from his
          fellowships in Australia and the USA. Holding a prestigious FIFA
          Diploma in Football Medicine, he understands the unique demands of
          athletes. Whether you are dealing with an ACL tear, a meniscus injury,
          or a shoulder dislocation, Dr. Nihar Modi prioritizes minimally
          invasive techniques (arthroscopy) to ensure faster recovery, less
          pain, and a safe return to your active lifestyle.
        </p>
      </div>
    </section>

    <div class="bg-white min-h-screen pb-20 md:pb-32 pt-12 md:pt-24">
      <!-- Section 1: Education -->
      <section class="container mx-auto px-6 mb-24 md:mb-32">
        <div
          class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-20 items-start"
        >
          <div class="order-2 lg:order-1 lg:col-span-7">
            <h2 class="text-3xl font-mirage text-primary pb-4">
              Education & Qualifications
            </h2>
            <div class="space-y-6">
              <div v-for="(edu, idx) in education" :key="idx">
                <h4 class="text-lg font-bold text-gray-800 mb-1">
                  {{ edu.title }}
                  <span class="text-gray-500 font-normal ml-1 text-sm"
                    >({{ edu.date }})</span
                  >
                </h4>
                <p class="text-gray-600 leading-relaxed">{{ edu.desc }}</p>
              </div>
            </div>
          </div>
          <div class="order-1 lg:order-2 lg:col-span-5 lg:sticky lg:top-32">
            <img width="800" height="1000"
              src="/about/graduation.png"
              alt="Education"
              class="w-full h-auto object-cover"
            />
          </div>
        </div>
      </section>

      <!-- Section 2: Appointments & Training -->
      <section class="container mx-auto px-6 mb-24 md:mb-32">
        <div
          class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-20 items-start"
        >
          <div class="order-1 lg:order-1 lg:col-span-5 lg:sticky lg:top-32">
            <img width="800" height="1000"
              src="/about/academic.png"
              alt="Appointments and Training"
              class="w-full h-auto object-cover"
            />
          </div>
          <div class="order-2 lg:order-2 lg:col-span-7 space-y-16">
            <div>
              <h2 class="text-3xl font-mirage text-primary pb-4">
                Appointments & Fellowships
              </h2>
              <div class="space-y-6">
                <div v-for="(fel, idx) in fellowships" :key="idx">
                  <h4 class="text-lg font-bold text-gray-800 mb-1">
                    {{ fel.title }}
                    <span class="text-gray-500 font-normal ml-1 text-sm"
                      >({{ fel.date }})</span
                    >
                  </h4>
                  <p class="text-gray-600 leading-relaxed">{{ fel.desc }}</p>
                </div>
              </div>
            </div>

            <div>
              <h2 class="text-3xl font-mirage text-primary pb-4">
                Speciality Training Courses
              </h2>
              <ul
                class="list-disc space-y-4 text-gray-600 leading-relaxed ml-4"
              >
                <li v-for="(course, idx) in specialityCourses" :key="idx">
                  {{ course }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Section 3: Research & Publications -->
      <section class="container mx-auto px-6 mb-24 md:mb-32">
        <div
          class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-20 items-start"
        >
          <div class="order-2 lg:order-1 lg:col-span-7 space-y-16">
            <div>
              <h2 class="text-3xl font-mirage text-primary pb-4">
                Research Experience
              </h2>
              <h4 class="text-lg font-bold text-gray-800 mb-2">
                Post Graduate Thesis
              </h4>
              <p class="text-gray-600 leading-relaxed">{{ researchThesis }}</p>
            </div>

            <div>
              <h4 class="text-lg font-bold text-gray-800 mb-4">
                Published Articles (Highlights)
              </h4>
              <ul
                class="list-disc space-y-4 text-gray-600 leading-relaxed ml-4 mb-6"
              >
                <li v-for="(article, idx) in publishedArticles" :key="idx">
                  {{ article }}
                </li>
              </ul>

              <!-- ResearchGate Academic Verification -->
              <div
                class="mt-6 p-4 rounded-xl bg-slate-50 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4"
              >
                <div class="flex items-center gap-3">
                  <div
                    class="w-10 h-10 rounded-lg bg-[#00ccbb]/10 text-[#00a89a] flex items-center justify-center font-bold text-sm shrink-0 border border-[#00ccbb]/20"
                  >
                    RG
                  </div>
                  <div>
                    <div class="text-sm font-bold text-gray-900">
                      25+ Peer-Reviewed Publications
                    </div>
                    <div class="text-xs text-gray-500">
                      Explore full academic citations, co-authorships, and full-text studies
                    </div>
                  </div>
                </div>
                <div class="flex flex-wrap items-center gap-2.5 w-full sm:w-auto">
                  <a
                    href="https://www.researchgate.net/profile/Nihar-Modi-3"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-xs font-semibold text-primary hover:text-primary/80 bg-white border border-slate-200 px-4 py-2 rounded-lg shadow-2xs hover:shadow-xs transition-all whitespace-nowrap flex-1 sm:flex-initial justify-center"
                  >
                    <span>View on ResearchGate</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                    </svg>
                  </a>
                  <a
                    href="https://pubmed.ncbi.nlm.nih.gov/?term=Modi+N&cauthor_id=34790611"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-xs font-semibold text-primary hover:text-primary/80 bg-white border border-slate-200 px-4 py-2 rounded-lg shadow-2xs hover:shadow-xs transition-all whitespace-nowrap flex-1 sm:flex-initial justify-center"
                  >
                    <span>View on PubMed</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                    </svg>
                  </a>
                </div>
              </div>
            </div>

            <div>
              <h2 class="text-3xl font-mirage text-primary pb-4">
                Presentations
              </h2>
              <ul
                class="list-disc space-y-4 text-gray-600 leading-relaxed ml-4"
              >
                <li v-for="(pres, idx) in presentations" :key="idx">
                  {{ pres }}
                </li>
              </ul>
            </div>
          </div>
          <div class="order-1 lg:order-2 lg:col-span-5 lg:sticky lg:top-32">
            <img width="800" height="1000"
              src="/about/publications.png"
              alt="Research and Publications"
              class="w-full h-auto object-cover"
            />
          </div>
        </div>
      </section>

      <!-- Section 4: Awards, Memberships & Hobbies -->
      <section class="container mx-auto px-6">
        <div
          class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-20 items-start"
        >
          <div class="order-1 lg:order-1 lg:col-span-5 lg:sticky lg:top-32">
            <img width="800" height="1000"
              src="/about/awards.png"
              alt="Awards and More"
              class="w-full h-auto object-cover"
            />
          </div>
          <div class="order-2 lg:order-2 lg:col-span-7 space-y-16">
            <div>
              <h2 class="text-3xl font-mirage text-primary pb-4">Awards</h2>
              <div class="space-y-6">
                <div v-for="(award, idx) in awards" :key="idx">
                  <h4 class="text-lg font-bold text-gray-800 mb-1">
                    {{ award.title }}
                  </h4>
                  <p class="text-gray-600 leading-relaxed">{{ award.desc }}</p>
                </div>
              </div>
            </div>

            <div class="space-y-16">
              <div>
                <h2 class="text-3xl font-mirage text-primary pb-4">
                  Memberships
                </h2>
                <ul
                  class="list-disc space-y-4 text-gray-600 leading-relaxed ml-4"
                >
                  <li v-for="(mem, idx) in memberships" :key="idx">
                    {{ mem }}
                  </li>
                </ul>
              </div>
              <div>
                <h2 class="text-3xl font-mirage text-primary pb-4">Hobbies</h2>
                <div class="space-y-4">
                  <p
                    v-for="(para, idx) in hobbies"
                    :key="idx"
                    class="text-gray-600 leading-relaxed"
                  >
                    {{ para }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>
