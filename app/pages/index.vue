<script setup lang="ts">
// Home page
useHead({
  title: "Orthopedic & Sports Surgeon in Bandra & Mumbai | Dr. Nihar Modi",
  meta: [
    {
      name: "description",
      content:
        "Consult Dr. Nihar Modi (Dr. Modi), Orthopedic (Orthopaedic) & Sports Surgeon in Bandra West & Santacruz West, Mumbai. Specialist care for knee pain, ACL tears, shoulder injuries & joint preservation at Holy Family & Lilavati Hospital. Call +91 98330 66702.",
    },
  ],
});

useSchemaOrg([
  defineWebPage(),
  defineQuestion({
    name: "Where does Dr. Nihar Modi consult in Bandra and Mumbai?",
    acceptedAnswer:
      "Dr. Nihar Modi conducts outpatient consultations at the Santacruz West / Khar corridor and is attached as a specialist orthopedic and sports surgeon in Bandra West at Holy Family Hospital (St. Andrew's Road) and Lilavati Hospital, as well as S. L. Raheja Hospital (Mahim), P. D. Hinduja Hospital (Mahim), and Apollo Spectra Hospitals.",
  }),
  defineQuestion({
    name: "What conditions does an orthopaedic and sports surgeon treat?",
    acceptedAnswer:
      "Specialist evaluation and treatment are provided for sports injuries, knee ligament tears (ACL, PCL), meniscus injuries, shoulder dislocations, rotator cuff tears, cartilage lesions, and joint arthritis.",
  }),
  defineQuestion({
    name: "Is a Sports Orthopedic Surgeon different from a regular Orthopedic Doctor?",
    acceptedAnswer:
      "No. Every Sports Orthopedic Surgeon is first a fully qualified Orthopedic Surgeon (M.S. / D.N.B. Orthopaedics) trained to treat everyday fractures, arthritis, back and joint pain, and joint replacements for patients of all ages—with additional fellowship training in minimally invasive keyhole (arthroscopic) sports surgery.",
  }),
  defineQuestion({
    name: "How can I book an appointment or MRI review with Dr. Nihar Modi?",
    acceptedAnswer:
      "Appointments and clinical MRI reviews can be arranged directly by calling or sending a WhatsApp message to +91 98330 66702, or through the appointment booking form on drniharmodi.com.",
  }),
]);
</script>
<template>
  <div>
    <HeroSection />
    <LogoScroller />
    <IntroSection />
    <!-- <StatsBanner /> -->
    <SpecialisedAreas />
    <QuoteBanner />
    <ConditionsGrid />
    <TreatmentTechniques />
    <GallerySection />
    <TestimonialsSection />
    <LatestArticles />
    <PatientEducation />
  </div>
</template>
