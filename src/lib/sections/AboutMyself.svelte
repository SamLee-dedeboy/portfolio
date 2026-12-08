<script lang="ts">
  import { copyTextToClipboard } from "../../utils";
  export let top = 0;
  export let left = 0;
  let showVisPhoto = false;
  let showBayDeltaPhotos = false;
  /** define section coordinates */
  // const top = -1000
  // const left = 380
  const top_css = `${top}px`;
  const left_css = `${left}px`;

  /** define activator coordinates */
  export const activators = [
    {
      header: "start_to_myself",
      label: "About Myself",
      src: {
        x: 700,
        y: 100,
        width: 120,
        height: 50,
      },
      dst: {
        label: "Back to start",
        x: left || 0 + 260,
        y: top,
        width: 0,
        height: 0,
      },
      turning_point: {
        x: 700,
        y: top,
      },
    },
    // dst
    {
      header: "myself_to_start",
      label: "Back to start",
      src: {
        x: left || 0 + 50,
        y: top,
        width: 100,
        height: 20,
      },
      dst: {
        x: 400,
        y: 0,
        width: 0,
        height: 0,
      },
      // turning_point: {
      //     x: 1000,
      //     y: top,
      // }
    },
  ];
</script>

<div class="section myself">
  <h2 class="section-header mb-1">About Myself</h2>
  <div class="content-container flex gap-x-2">
    <div
      class="profile-image-container w-32 h-32 sm:w-40 sm:h-40 shrink-0 self-center sm:self-start"
    >
      <img
        src="profile_image.jpg"
        alt="Sam Yu-Te Lee"
        width="160"
        height="160"
        fetchpriority="high"
        class="profile-image-primary w-32 h-32 sm:w-40 sm:h-40"
      />
      <img
        src="profile_image_hidden.jpg"
        alt="Sam Yu-Te Lee"
        width="160"
        height="160"
        class="profile-image-hidden hidden w-32 h-32 sm:w-40 sm:h-40"
      />
      <!-- <span class="whitespace-nowrap text-sm text-gray-400 italic"
        >Sam judging his own intro</span
      > -->
    </div>
    <div class="max-w-[40rem] flex flex-wrap shrink gap-y-1 gap-x-1">
      <div>
        I will soon be joining Microsoft (Redmond) as an Applied Scientist. I
        recently received my PhD in Computer Science from the University of
        California, Davis, where I was a member of the
        <a target="_blank" href="https://vidi.cs.ucdavis.edu/">VIDI Lab</a>,
        advised by
        <a target="_blank" href="https://web.cs.ucdavis.edu/~ma/"
          >Prof. Kwan-Liu Ma</a
        >. My PhD work was in Visual Text Analytics and Human-AI Interaction:
        visual tools that help people make use of large document collections
        with AI.
        <br />
        More recently, I study how people work with AI agents that write code,
        build charts, and run analyses on their behalf.
        <span class="font-semibold italic"
          >I design interfaces that harness the best of agents while keeping
          people in charge: monitoring their progress, controlling their
          direction, and exercising human judgment along the way.
        </span>
        <br />
        The best way to reach me is through email:
        <span
          class="copy-email inline-flex items-center gap-x-1 rounded-md px-1"
          tabindex="0"
          role="button"
          on:click={() => {
            copyTextToClipboard("ytlee@ucdavis.edu");
          }}
          on:keyup={() => {}}
        >
          ytlee@ucdavis.edu
          <svg
            class="not-check-icon w-4 h-4"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <rect width="14" height="14" x="8" y="8" rx="2" ry="2" />
            <path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2" />
          </svg>
          <svg
            class="check-icon w-4 h-4 hidden"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path d="m12 15 2 2 4-4" />
            <rect width="14" height="14" x="8" y="8" rx="2" ry="2" />
            <path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2" />
          </svg>
        </span>
        <div class="mt-5 italic" style="color: var(--text-1)">
          <div class="font-semibold text-[1.0rem] divide-y">
            <!-- (Currently working as a UX Research Intern at Microsoft. Welcome to
            Connect!) -->
            <p>Recent News:</p>
            <p class="ml-2">
              <span class="text-sm" style="color: var(--text-3)">
                [Dec 2026]
              </span>
              I graduated with my
              <strong>PhD in Computer Science</strong>
              from UC Davis, and will soon be joining
              <strong> Microsoft </strong>
              (Redmond) as an Applied Scientist!
            </p>
            <div class="ml-2">
              <p>
                <span class="text-sm" style="color: var(--text-3)">
                  [Sep 2026]
                </span>
                I presented in the special session
                <span class="italic" style="color: var(--text-3)"
                  >Just Transitions in the Delta: Co-designing, modeling,
                  visualizing and assessing salinity and climate adaptation
                  scenarios</span
                >
                at the
                <a
                  target="_blank"
                  href="https://www.baydeltascienceconference.com/"
                  >Bay-Delta Science Conference</a
                >, where we also hosted an
                <a
                  target="_blank"
                  href="https://www.baydeltascienceconference.com/abstracts/art-sessions"
                  >artwork exhibition</a
                >.
                <button
                  type="button"
                  class="vis-photo-toggle"
                  on:click={() => (showBayDeltaPhotos = !showBayDeltaPhotos)}
                >
                  {showBayDeltaPhotos ? "[hide photos]" : "[photos]"}
                </button>
              </p>
              {#if showBayDeltaPhotos}
                <div class="mt-1 flex flex-wrap gap-2">
                  <img
                    src="bay_delta_2026_talk.jpg"
                    alt="Presenting Co-designing Salinity Visualization for Public Science Communication at the 2026 Bay-Delta Science Conference"
                    class="w-full sm:w-[23.5rem] h-auto rounded-md object-contain"
                  />
                  <img
                    src="bay_delta_2026_exhibit.jpg"
                    alt="The Just Transitions in the Delta exhibition: poster, touch display and scenario stations"
                    class="w-full sm:w-[23.5rem] h-auto rounded-md object-contain"
                  />
                  <img
                    src="bay_delta_2026_visitors.jpg"
                    alt="Visitors exploring the adaptation scenarios at the exhibition"
                    class="w-full sm:w-[23.5rem] h-auto rounded-md object-contain"
                  />
                </div>
              {/if}
            </div>
            <p class="ml-2">
              <span class="text-sm" style="color: var(--text-3)">
                [Jun 2026]
              </span>
              I joined
              <strong> Microsoft </strong>
              (Redmond) for the summer as an Applied Science Intern, working with
              <a target="_blank" href="https://www.linkedin.com/in/aferng"
                >Alice Ferng</a
              >!
            </p>
            <div class="ml-2">
              <p>
                <span class="text-sm" style="color: var(--text-3)">
                  [Nov 2025]
                </span>
                I presented our paper
                <span class="italic" style="color: var(--text-3)"
                  >HINTs: Sensemaking on large collections of documents with
                  Hypergraph visualization and Intelligent agents</span
                >
                at
                <strong> IEEE VIS 2025</strong>.
                <button
                  type="button"
                  class="vis-photo-toggle"
                  on:click={() => (showVisPhoto = !showVisPhoto)}
                >
                  {showVisPhoto ? "[hide photo]" : "[photo]"}
                </button>
              </p>
              {#if showVisPhoto}
                <img
                  src="vis2025.jpg"
                  alt="Presenting HINTs at IEEE VIS 2025"
                  class="mt-1 w-full sm:w-[30rem] h-auto rounded-md object-contain"
                />
              {/if}
            </div>
          </div>
        </div>
      </div>
      <div class="flex gap-x-1 mt-1">
        <div>
          <a href="https://www.linkedin.com/in/sam-ytlee" target="_blank"
            ><img
              src="linkedin.svg"
              alt="LinkedIn"
              class="bg-white outline outline-1 outline-gray-300 shadow-md rounded-sm p-1 hover:bg-gray-200"
            /></a
          >
        </div>
        <a href="https://github.com/SamLee-dedeboy" target="_blank"
          ><img
            src="github.svg"
            alt="GitHub"
            class="bg-white outline outline-1 outline-gray-300 shadow-md rounded-sm p-1 hover:bg-gray-200"
          /></a
        >
        <a
          href="https://scholar.google.com/citations?user=t3aBBfAAAAAJ&amp;hl=en&amp;oi=sra"
          target="_blank"
          ><img
            src="Google_Scholar_logo.svg"
            alt="Google Scholar"
            class="bg-white w-8 h-8 outline outline-1 outline-gray-300 shadow-md rounded-sm p-1 hover:bg-gray-200"
          /></a
        >
      </div>
    </div>
  </div>
</div>

<style lang="postcss">
  .myself {
    top: --var("top_css");
    left: --var("left_css");
  }

  .paragraph {
  }

  .profile-image-container:hover {
    & .profile-image-hidden {
      display: inline;
    }
    & .profile-image-primary {
      display: none;
    }
  }

  .copy-email {
    color: var(--text-1);
    background: color-mix(in srgb, var(--text-1) 10%, transparent);
    outline: 1px solid color-mix(in srgb, var(--text-1) 25%, transparent);
    cursor: pointer;
    transition: background 0.15s ease;
  }

  .copy-email:hover {
    background: color-mix(in srgb, var(--text-1) 18%, transparent);
  }

  .copy-email:focus {
    & .not-check-icon {
      display: none;
    }
    & .check-icon {
      display: inline;
    }
  }
  .vis-photo-toggle {
    color: var(--text-link, var(--pair-color));
    cursor: pointer;
    font-size: 0.875rem;
  }
  .vis-photo-toggle:hover {
    text-decoration: underline;
  }
  @media (max-width: 640px) {
    .content-container {
      flex-direction: column;
      row-gap: 0.25rem;
    }
  }
</style>
