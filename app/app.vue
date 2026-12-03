<script setup lang="ts">
import { defineLocalBusiness } from "nuxt-schema-org/schema";

useSchemaOrg([
  defineLocalBusiness({
    "@type": "Physician" as any,
    "@id": "https://drniharmodi.com/#physician",
    name: "Dr. Nihar Modi",
    jobTitle: "Orthopedic and Sports Surgeon",
    description:
      "Dr. Nihar Modi is a specialist orthopedic (orthopaedic) and sports surgeon in Bandra and Mumbai, specializing in arthroscopic surgery, ACL reconstruction, shoulder surgery, joint preservation, and joint replacement.",
    url: "https://drniharmodi.com/",
    telephone: "+91 98330 66702",
    image: "https://drniharmodi.com/about-dr-nihar-modi.webp",
    medicalSpecialty: [
      {
        "@type": "MedicalSpecialty",
        name: "Orthopedic Surgery",
      },
      {
        "@type": "MedicalSpecialty",
        name: "Orthopaedic Surgery",
      },
      {
        "@type": "MedicalSpecialty",
        name: "Sports Medicine",
      },
      {
        "@type": "MedicalSpecialty",
        name: "Joint Replacement Surgery",
      },
      {
        "@type": "MedicalSpecialty",
        name: "Arthroscopy",
      },
    ],
    address: {
      "@type": "PostalAddress",
      streetAddress: "Bandra West / Santacruz West / Khar",
      addressLocality: "Mumbai",
      addressRegion: "Maharashtra",
      postalCode: "400050",
      addressCountry: "IN",
    },
    areaServed: [
      {
        "@type": "Place",
        name: "Bandra, Mumbai",
        sameAs: "https://www.wikidata.org/wiki/Q790339",
      },
      {
        "@type": "Place",
        name: "Bandra West, Mumbai",
      },
      {
        "@type": "Place",
        name: "Bandra East (BKC), Mumbai",
      },
      {
        "@type": "Place",
        name: "Khar West, Mumbai",
      },
      {
        "@type": "Place",
        name: "Santacruz West, Mumbai",
      },
      {
        "@type": "City",
        name: "Mumbai",
        sameAs: "https://www.wikidata.org/wiki/Q1156",
      },
    ],
    hospitalAffiliation: [
      {
        "@type": "Hospital",
        name: "Holy Family Hospital & Medical Research Center, Bandra West",
        address: {
          "@type": "PostalAddress",
          streetAddress: "St. Andrew's Road, Bandra West",
          addressLocality: "Mumbai",
          postalCode: "400050",
          addressCountry: "IN",
        },
      },
      {
        "@type": "Hospital",
        name: "Lilavati Hospital & Research Centre, Bandra West",
        address: {
          "@type": "PostalAddress",
          streetAddress: "A-791, Bandra Reclamation, Bandra West",
          addressLocality: "Mumbai",
          postalCode: "400050",
          addressCountry: "IN",
        },
      },
      {
        "@type": "Hospital",
        name: "S. L. Raheja Hospital, Mahim",
      },
      {
        "@type": "Hospital",
        name: "Apollo Spectra Hospitals, Mumbai",
      },
    ],
    sameAs: [
      "https://www.linkedin.com/in/dr-nihar-modi-8702672a4/",
      "https://www.instagram.com/dr_sportho/",
      "https://www.youtube.com/@dr_sportho",
      "https://www.researchgate.net/profile/Nihar-Modi-3",
      "https://www.google.com/maps/place/Dr.+Nihar+Modi/@19.0556717,72.8321864,17z/data=!3m1!4b1!4m6!3m5!1s0x3be7c90040600f91:0x16abcd80ff8ae9f8!8m2!3d19.0556717!4d72.8321864!16s%2Fg%2F11whdlthql",
    ],
  }) as any,
]);
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<style>
html {
  scroll-behavior: smooth;
}
</style>
