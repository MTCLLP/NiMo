<script setup lang="ts">
import { ref } from "vue";

const isSidebarOpen = ref(false);
const isResourcesOpen = ref(false);
</script>

<template>
  <header
    class="absolute top-0 left-0 w-full z-20 flex items-center justify-between px-8 py-6 pointer-events-none"
  >
    <!-- Logo -->
    <NuxtLink
      to="/"
      class="flex items-center gap-3 hover:opacity-80 transition-opacity min-w-0 pr-4 pointer-events-auto"
    >
      <img
        width="74"
        height="74"
        src="/dr-nihar-modi-logo.png"
        alt="Logo"
        class="h-12 md:h-14 w-auto shrink-0"
      />
      <div
        class="text-xl md:text-2xl font-mirage text-primary leading-tight min-w-0"
      >
        <!-- <span
          class="text-xs md:text-sm font-sans uppercase tracking-widest text-gray-500 block mb-[-4px]"
          >Doctor</span
        > -->
        Dr. Nihar Modi
        <span
          class="text-[10px] md:text-xs font-sans text-gray-700 block mt-1 tracking-wider whitespace-normal leading-tight opacity-80 md:max-w-[400px]"
          >Reg. No. MMC 2019/04/2851 | M. S. Ortho | D.N.B. Ortho | MRCS
          (England) | Diploma in Football Medicine (FIFA) | Fellowship in
          Shoulder, Elbow & Knee Sports injuries, Arthroscopy and Arthroplasty
          (Australia, USA)</span
        >
      </div>
    </NuxtLink>

    <!-- Right side navigation -->
    <div class="flex flex-col items-end gap-3 shrink-0 pointer-events-auto">
      <!-- Top Social Icons -->
      <div class="hidden md:flex gap-3 items-center">
        <UiSocialLink
          platform="linkedin"
          href="https://www.linkedin.com/in/dr-nihar-modi-8702672a4/"
          target="_blank"
        />
        <UiSocialLink
          platform="instagram"
          href="https://www.instagram.com/dr_sportho/"
          target="_blank"
        />
        <UiSocialLink
          platform="youtube"
          href="https://www.youtube.com/@dr_sportho"
          target="_blank"
        />
        <UiSocialLink
          platform="whatsapp"
          href="https://wa.me/919833066702"
          target="_blank"
        />
      </div>

      <div class="flex items-center gap-8">
        <!-- Nav Links -->
        <nav
          class="hidden lg:flex items-center gap-7 text-sm font-medium text-gray-700"
        >
          <NuxtLink to="/" class="hover:text-primary transition-colors"
            >Home</NuxtLink
          >
          <NuxtLink to="/about" class="hover:text-primary transition-colors"
            >About</NuxtLink
          >
          <NuxtLink
            to="/conditions"
            class="hover:text-primary transition-colors"
            >Conditions</NuxtLink
          >
          <NuxtLink
            to="/procedures"
            class="hover:text-primary transition-colors"
            >Procedures</NuxtLink
          >

          <!-- Resources Dropdown -->
          <div
            class="relative"
            @mouseenter="isResourcesOpen = true"
            @mouseleave="isResourcesOpen = false"
          >
            <button
              type="button"
              class="flex items-center gap-1.5 hover:text-primary transition-colors cursor-pointer focus:outline-none py-2"
              :class="{ 'text-primary': isResourcesOpen }"
              @click="isResourcesOpen = !isResourcesOpen"
              aria-haspopup="true"
              :aria-expanded="isResourcesOpen"
            >
              <span>Resources</span>
              <svg
                class="w-3.5 h-3.5 transition-transform duration-200"
                :class="{ 'rotate-180': isResourcesOpen }"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M19 9l-7 7-7-7"
                />
              </svg>
            </button>

            <!-- Dropdown Menu -->
            <div
              v-show="isResourcesOpen"
              class="absolute left-1/2 -translate-x-1/2 top-full pt-1 w-52 z-50 transition-all duration-200"
            >
              <div
                class="bg-white rounded-xl shadow-xl border border-gray-100 py-1.5 overflow-hidden"
              >
                <NuxtLink
                  to="/blog"
                  @click="isResourcesOpen = false"
                  class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-slate-50 hover:text-primary transition-colors"
                >
                  <img
                    width="16"
                    height="16"
                    src="/sidebar/icon-blog-dr-nihar-modi.svg"
                    class="w-4 h-4 opacity-70"
                    alt="Blog"
                  />
                  <span>Blog & Articles</span>
                </NuxtLink>
                <NuxtLink
                  to="/faqs"
                  @click="isResourcesOpen = false"
                  class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-slate-50 hover:text-primary transition-colors"
                >
                  <img
                    width="16"
                    height="16"
                    src="/sidebar/icon-terms-and-conditions-dr-nihar-modi.svg"
                    class="w-4 h-4 opacity-70"
                    alt="FAQs"
                  />
                  <span>FAQs</span>
                </NuxtLink>
                <NuxtLink
                  to="/educational-videos"
                  @click="isResourcesOpen = false"
                  class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-slate-50 hover:text-primary transition-colors"
                >
                  <img
                    width="16"
                    height="16"
                    src="/icon-play-dr-nihar-modi.svg"
                    class="w-4 h-4 opacity-70"
                    alt="Videos"
                  />
                  <span>Educational Videos</span>
                </NuxtLink>
                <NuxtLink
                  to="/testimonials"
                  @click="isResourcesOpen = false"
                  class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-slate-50 hover:text-primary transition-colors"
                >
                  <img
                    width="16"
                    height="16"
                    src="/sidebar/icon-treatment-techniques-dr-nihar-modi.svg"
                    class="w-4 h-4 opacity-70"
                    alt="Testimonials"
                  />
                  <span>Testimonials</span>
                </NuxtLink>
              </div>
            </div>
          </div>

          <NuxtLink to="/contact" class="hover:text-primary transition-colors"
            >Contact</NuxtLink
          >
        </nav>

        <!-- Hamburger (mobile/tablet only) -->
        <button
          aria-label="Open menu"
          @click="isSidebarOpen = true"
          class="lg:hidden p-2 ml-4 cursor-pointer focus:outline-none"
        >
          <img
            width="24"
            height="24"
            src="/icon-hamburger-dr-nihar-modi.svg"
            alt="Menu"
            class="w-6 h-6"
          />
        </button>
      </div>
    </div>

    <!-- Sidebar Overlay -->
    <div
      v-if="isSidebarOpen"
      class="fixed inset-0 bg-black/50 z-[60] transition-opacity pointer-events-auto"
      @click="isSidebarOpen = false"
    ></div>

    <div
      class="fixed top-0 right-0 h-full w-80 bg-white z-[70] transform transition-all duration-300 ease-in-out flex flex-col shadow-2xl pointer-events-auto"
      :class="
        isSidebarOpen
          ? 'translate-x-0 opacity-100 visible'
          : 'translate-x-full opacity-0 invisible'
      "
    >
      <!-- Close Button -->
      <div class="flex justify-end p-4 pb-2">
        <button
          @click="isSidebarOpen = false"
          class="p-2 text-gray-500 hover:text-gray-800 transition-colors cursor-pointer"
          aria-label="Close menu"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            ></path>
          </svg>
        </button>
      </div>

      <!-- Menu Items -->
      <div
        class="flex-grow flex flex-col px-8 pt-0 pb-2 gap-4 text-lg font-medium text-gray-800 overflow-y-auto"
      >
        <NuxtLink
          to="/"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-home-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Home Icon"
          />
          Home
        </NuxtLink>
        <NuxtLink
          to="/about"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-about-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="About Icon"
          />
          About
        </NuxtLink>
        <NuxtLink
          to="/conditions"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-conditions-treated-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Conditions Icon"
          />
          Conditions
        </NuxtLink>
        <NuxtLink
          to="/procedures"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-specialised-area-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Procedures Icon"
          />
          Procedures
        </NuxtLink>
        <NuxtLink
          to="/testimonials"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img width="24" height="24"
            src="/sidebar/icon-treatment-techniques-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Testimonials Icon"
          />
          Testimonials
        </NuxtLink>
        <NuxtLink
          to="/faqs"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-terms-and-conditions-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="FAQs Icon"
          />
          FAQs
        </NuxtLink>
        <NuxtLink
          to="/blog"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-blog-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Blog Icon"
          />
          Blog
        </NuxtLink>
        <NuxtLink
          to="/educational-videos"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/icon-play-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Educational Videos Icon"
          />
          Educational Videos
        </NuxtLink>
        <NuxtLink
          to="/contact"
          @click="isSidebarOpen = false"
          class="flex items-center gap-4 hover:text-primary transition-colors border-b border-gray-100 pb-4"
        >
          <img
            width="24"
            height="24"
            src="/sidebar/icon-contact-dr-nihar-modi.svg"
            class="w-6 h-6"
            alt="Contact Icon"
          />
          Contact
        </NuxtLink>
      </div>

      <!-- Social Media Icons in a row -->
      <div class="p-8 pb-12">
        <div class="flex gap-4 items-center">
          <UiSocialLink
            platform="linkedin"
            href="https://www.linkedin.com/in/dr-nihar-modi-8702672a4/"
            target="_blank"
          />
          <UiSocialLink
            platform="instagram"
            href="https://www.instagram.com/dr_sportho/"
            target="_blank"
          />
          <UiSocialLink
            platform="youtube"
            href="https://www.youtube.com/@dr_sportho"
            target="_blank"
          />
          <UiSocialLink
            platform="whatsapp"
            href="https://wa.me/919833066702"
            target="_blank"
          />
        </div>
      </div>
    </div>
  </header>
</template>
