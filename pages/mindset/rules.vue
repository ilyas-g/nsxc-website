<template lang="">
    <VueLenis root :options="lenisOptions" />
  <Header @toggle-contact="toggleContact(true)" />

    <main class='rulesPage'>
      <section class="mb-5">
        <h1 class='text-center'>{{ t("rulesTitle") }}</h1>
        
        <h2 class="anchor" id="codeOfConduct">{{ t("rulesCodeOfConduct") }}</h2>
        <p>{{ t("rulesPreambule") }}</p>

        <div>
          <h3 id="rulesValues">{{ t("rulesValues") }}</h3>
          <ul>
            <li>{{ t("valueCommunity") }}</li>
            <li>{{ t("ValueRespect") }}</li>
            <li>{{ t("ValueIntegrity") }}</li>
            <li>{{ t("ValueGlobal") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesProhibitions">{{ t("rulesProhibitions") }}</h3>
          <ul>
            <li>{{ t("Prohibition1") }}</li>
            <li>{{ t("Prohibition2") }}</li>
            <li>{{ t("Prohibition3") }}</li>
            <li>{{ t("Prohibition4") }}</li>
            <li>{{ t("Prohibition5") }}</li>
            <li>{{ t("Prohibition6") }}</li>
            <li>{{ t("Prohibition7") }}</li>
            <li>{{ t("Prohibition8") }}</li>
            <li>{{ t("Prohibition9") }}</li>
            <li>{{ t("Prohibition10") }}</li>
            <li>{{ t("Prohibition11") }}</li>
            <li>{{ t("Prohibition12") }}</li>
            <li>{{ t("Prohibition13") }}</li>
            <li>{{ t("Prohibition14") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesSocials">{{ t("rulesSocials") }}</h3>
          <ul>
            <li>{{ t("rulesSocials1") }}</li>
            <li>{{ t("rulesSocials2") }}</li>
            <li>{{ t("rulesSocials3") }}</li>
            <li>{{ t("rulesSocials4") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesConsequences">{{ t("rulesConsequences") }}</h3>
          <ul>
            <li>{{ t("rulesConsequences1") }}</li>
            <li>{{ t("rulesConsequences2") }}</li>
            <li>{{ t("rulesConsequences3") }}</li>
            <li>{{ t("rulesConsequences4") }}</li>
          </ul>
          <p>{{ t("rulesConsequences5") }}</p>
        </div>

        <h2 class="anchor" id="tournamentRules">{{ t("rulesTournamentsTitle") }}</h2>
        <p>{{ t("ruleGlobal") }}</p>
        <p>{{ t("2xkoRulesChange") }}</p>

        <div>
          <h3 id="rulesTournamentsPlayers">{{ t("rulesTournamentsPlayersTitle") }}</h3>
          <ul>
          <li>{{ t("rulesTournamentsPlayers1") }}</li>
          <li>{{ t("rulesTournamentsPlayers2") }}</li>
          <li>{{ t("rulesTournamentsPlayers3") }}</li>
          <li>{{ t("rulesTournamentsPlayers4") }}</li>
          <li>{{ t("rulesTournamentsPlayers5") }}</li>
          <li>{{ t("rulesTournamentsPlayers6") }}</li>
          <li>{{ t("rulesTournamentsPlayers7") }}</li>
          <li>{{ t("rulesTournamentsPlayers8") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesTournamentsCoaching">{{ t("rulesTournamentsCoachingTitle") }}</h3>
          <ul>
            <li>{{ t("rulesTournamentsCoaching1") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesTournamentsControllers">{{ t("rulesTournamentsControllersTitle") }}</h3>
          <ul>
            <li>{{ t("rulesTournamentsControllers1") }}</li>
            <li>{{ t("rulesTournamentsControllers2") }}</li>
          </ul>
        </div>

        <div>
          <h3 id="rulesTournamentsBrackets">{{ t("rulesTournamentsBracketsTitle") }}</h3>
          <ul>
            <li>{{ t("rulesTournamentsBrackets1") }}</li>
            <li>{{ t("rulesTournamentsBrackets2") }}</li>
            <li>{{ t("rulesTournamentsBrackets3") }}</li>
          </ul>
        </div>

        <h2 class="anchor" id="rulesGamesTitle">{{ t("rulesGamesTitle") }}</h2>
        <p>{{ t("GamesWarning") }}</p>
        <div class="gameSection">
          <div>
            <img :src="sf6" alt="Street Fighter 6 Logo" />
          </div>
          <div>
            <h3 id="sf6rules">Street Fighter 6</h3>
            <ul>
              <li>{{ t("SF6Platform") }}</li>
              <li>{{ t("SF6Format") }}</li>
              <li>{{ t("SF6Rounds") }}</li>
              <li>{{ t("SF6Matches") }}</li>
              <li>{{ t("SF6Timer") }}</li>
              <li>{{ t("SF6Stage") }}</li>
              <li>{{ t("SF6Condition") }}</li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="t8" alt="Tekken 8 Logo" />
          </div>
          <div>
            <h3 id="t8rules">Tekken 8</h3>
            <ul>
              <li>{{ t("T8Platform") }}</li>
              <li>{{ t("T8Format") }}</li>
              <li>{{ t("T8Rounds") }}</li>
              <li>{{ t("T8Matches") }} {{ t("T8Finals") }}</li>
              <li>{{ t("T8Timer") }}</li>
              <li>{{ t("T8Stage") }}</li>
              <li>{{ t("T8Condition") }}</li>
              <li>{{ t("T8RuleSet") }} <NuxtLink to="https://www.bandainamcoent.com/legal/community-events/official-rules-twt" target="_blank">Tekken World Tour 2026</NuxtLink></li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="ggst" alt="Gulty Gear Strive Logo" />
            <img :src="arcc" alt="Arc World Tour 2026-2027" />
          </div>
          <div>
            <h3 id="ggstrules">Guilty Gear Strive</h3>
            <ul>
              <li>{{ t("GGSTPlatform") }}</li>
              <li>{{ t("GGSTFormat") }}</li>
              <li>{{ t("GGSTRounds") }}</li>
              <li>{{ t("GGSTMatches") }}</li>
              <li>{{ t("GGSTTimer") }}</li>
              <li>{{ t("GGSTCondition") }}</li>
              <li>{{ t("GGSTCharacters") }}</li>
              <li>{{ t("GGSTCharacetrsColor") }}</li>
              <li>{{ t("GGSTRuleSet") }} <NuxtLink to="https://www.arcsystemworks.asia/awt2025/pdf/AWT25_26rules_ENG_FIX.pdf" target="_blank">Arc World Tour 2026-2027</NuxtLink></li>
            </ul>
          </div>
        </div>


        <div class="gameSection">
          <div>
            <img :src="gbvsr" alt="Granblue Fantasy Versus: Rising Logo" />
            <img :src="gbvsrworldtour" alt="Granblue Fantasy Versus: Rising World Tour 2026" />
          </div>
          <div>
            <h3 id="gbvsrrules">Granblue Fantasy Versus: Rising</h3>
            <ul>
              <li>{{ t("GBVSRPlatform") }}</li>
              <li>{{ t("GBVSRFormat") }}</li>
              <li>{{ t("GBVSRRounds") }}</li>
              <li>{{ t("GBVSRMatches") }}</li>
              <li>{{ t("GBVSRTimer") }}</li>
              <li>{{ t("GBVSRStage") }}</li>
              <li>{{ t("GBVSRCondition") }}</li>
              <li>{{ t("GBVSRMusic") }}</li>
            </ul>
          </div>
        </div>


        <div class="gameSection">
          <div>
            <img :src="xko" alt="2XKO Logo" />
            <img :src="xko_challenger" alt="2XKO Challenger Logo" />
          </div>
          <div>
            <h3 id="2xko1v1rules">2XKO ({{ t("2xkoMixte") }} & Duo)</h3>
            <ul>
              <!-- <li>{{ t("2xkoPlatform") }}</li> -->
              <li>{{ t("2xkoFormat") }}</li>
              <li>{{ t("2xkoMatches") }} {{ t("2xkoFinals") }}</li>
              <li>{{ t("2xkoTimer") }}</li>
              <li>{{ t("2xkoStage") }}</li>
              <li>{{ t("2xkoCondition") }}</li>
              <li>{{ t("2xkoCondition3") }}</li>
              <li>{{ t("2xkoCondition2") }}</li>
              <li>{{ t("2xkoSOCD") }}</li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="marveltokon" alt="Marvel Tokon Logo" />
          </div>
          <div>
            <h3 id="tokonrules">MARVEL Tōkon: Fighting Souls</h3>
            <ul>
              <li>{{ t("TokonPlatform") }}</li>
              <li>{{ t("TokonFormat") }}</li>
              <li>{{ t("TokonRounds") }}</li>
              <li>{{ t("TokonMatches") }}</li>
              <li>{{ t("TokonFinals") }}</li>
              <li>{{ t("TokonTimer") }}</li>
              <li>{{ t("TokonStage") }}</li>
              <li>{{ t("TokonCondition") }}</li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="avatar" alt="Avatar Logo" />
          </div>
          <div>
            <h3 id="avatarrules">Avatar Legends The Fighting Game</h3>
            <ul>
              <li>{{ t("avatarPlatform") }}</li>
              <li>{{ t("avatarFormat") }}</li>
              <li>{{ t("avatarRounds") }}</li>
              <li>{{ t("avatarMatches") }}</li>
              <li>{{ t("avatarFinals") }}</li>
              <li>{{ t("avatarTimer") }}</li>
              <li>{{ t("avatarStage") }}</li>
              <li>{{ t("avatarCondition") }}</li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="ffcotw" alt="Fatal Fury: City of The Wolves Logo" />
          </div>
          <div>
            <h3 id="ffcotwrules">Fatal Fury: City of The Wolves</h3>
            <ul>
              <li>{{ t("FFCOTWPlatform") }}</li>
              <li>{{ t("FFCOTWFormat") }}</li>
              <li>{{ t("FFCOTWRounds") }}</li>
              <li>{{ t("FFCOTWMatches") }}</li>
              <li>{{ t("FFCOTWFinals") }}</li>
              <li>{{ t("FFCOTWTimer") }}</li>
              <li>{{ t("FFCOTWStage") }}</li>
              <li>{{ t("FFCOTWCondition") }}</li>
            </ul>
          </div>
        </div>


        <div class="gameSection">
          <div>
            <img :src="bbcf" alt="Blazblue Central Fiction Logo" />
          </div>
          <div>
            <h3 id="bbcfrules">Blazblue Central Fiction</h3>
            <ul>
              <li>{{ t("BlazbluePlatform") }}</li>
              <li>{{ t("BlazblueFormat") }}</li>
              <li>{{ t("BlazblueRounds") }}</li>
              <li>{{ t("BlazblueMatches") }}</li>
              <li>{{ t("BlazblueFinals") }}</li>
              <li>{{ t("BlazblueTimer") }}</li>
              <li>{{ t("BlazblueStage") }}</li>
              <li>{{ t("BlazblueCondition") }}</li>
              <li>{{ t("BlazblueSettings") }}</li>
            </ul>
          </div>
        </div>


        <div class="gameSection">
          <div>
            <img :src="mkxl" alt="Mortal Kombat XL Logo" />
          </div>
          <div>
            <h3 id="mkxlrules">Mortal Kombat XL</h3>
            <ul>
              <li>{{ t("MKXLPlatform") }}</li>
              <li>{{ t("MKXLFormat") }}</li>
              <li>{{ t("MKXLRounds") }}</li>
              <li>{{ t("MKXLMatches") }}</li>
              <li>{{ t("MKXLFinals") }}</li>
              <li>{{ t("MKXLTimer") }}</li>
              <li>{{ t("MKXLStage") }}</li>
              <li>{{ t("MKXLCondition") }}</li>
            </ul>
          </div>
        </div>

        <div class="gameSection">
          <div>
            <img :src="mariosmashfootball" alt="Mario Smash Football Logo" />
          </div>
          <div>
            <h3 id="mariosmashfootballrules">Mario Smash Football</h3>
            <ul>
              <li>{{ t("MarioStrikerPlatform") }}</li>
              <li>{{ t("MarioStrikerFormat") }}</li>
              <li>{{ t("MarioStrikerRegistration") }}</li>
              <li>{{ t("MarioStrikerStartTime") }}</li>
              <li>{{ t("MarioStrikerTournamentTime") }}</li>
              <li>{{ t("MarioStrikerController") }}</li>
              <li>{{ t("MarioStrikerLots") }}</li>
            </ul>
          </div>
        </div>
      </section>

      <aside class="sommaire">
        <div class='sticky mb-5'>
          <div>
            <p class='text-center text-uppercase title'>Sommaire</p>
            <ul>
              <li><a href="#codeOfConduct">{{ t("rulesCodeOfConduct") }}</a>
                <ul>
                  <li><a href="#rulesValues">{{ t("rulesValues") }}</a></li>
                  <li><a href="#rulesProhibitions">{{ t("rulesProhibitions") }}</a></li>
                  <li><a href="#rulesSocials">{{ t("rulesSocials") }}</a></li>
                  <li><a href="#rulesConsequences">{{ t("rulesConsequences") }}</a></li>
                </ul>
              </li>
              <li><a href="#tournamentRules">{{ t("rulesTournamentsTitle") }}</a>
                <ul>
                  <li><a href="#rulesTournamentsPlayers">{{ t("rulesTournamentsPlayersTitle") }}</a></li>
                  <li><a href="#rulesTournamentsCoaching">{{ t("rulesTournamentsCoachingTitle") }}</a></li>
                  <li><a href="#rulesTournamentsControllers">{{ t("rulesTournamentsControllersTitle") }}</a></li>
                  <li><a href="#rulesTournamentsBrackets">{{ t("rulesTournamentsBracketsTitle") }}</a></li>
                </ul>
              </li>
              <li><a href="#rulesGamesTitle">{{ t("rulesGamesTitle") }}</a>
                <ul>
                  <li><NuxtLink :to="localePath('/mindset/rules#sf6rules')">Street Fighter 6</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#t8rules')">Tekken 8</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#ggstrules')">Guilty Gear Strive</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#gbvsrrules')">Granblue Fantasy Versus: Rising</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#2xko1v1rules')">2XKO ({{ t("2xkoMixte") }})</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#2xko2v2rules')">2XKO (Duo)</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#tokonrules')">MARVEL Tōkon: Fighting Souls</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#avatarrules')">Avatar Legends The Fighting Game</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#ffcotwrules')">Fatal Fury: City of The Wolves</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#bbcfrules')">Blazblue Central Fiction</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#mkxlrules')">Mortal Kombat XL</NuxtLink></li>
                  <li><NuxtLink :to="localePath('/mindset/rules#mariosmashfootballrules')">Mario Smash Football</NuxtLink></li>
                </ul>
              </li>
            </ul>
          </div>
        </div>
      </aside>
    </main>
  <Footer @toggle-contact="toggleContact(true)" />
  <div v-if="isContact === true">
    <Contact mail="nsxc.pro@gmail.com" @toggle-contact="toggleContact(false)" />
  </div>
</template>

<script setup lang="ts">
import Header from '~/components/mindset/header/Header.vue'
import Footer from '~/components/mindset/footer/Footer.vue'
import Contact from '~/components/mindset/contactBlock/ContactBlock.vue'

import ArcWorldTour from '~/public/img/arcworldtour2025-2026.webp'

import sf6 from '~/public/img/games_logos/sf6.webp'
import xko from '~/public/img/games_logos/2xko.webp'
import xko_double from '~/public/img/games_logos/2xko-2v2.webp'
import t8 from '~/public/img/games_logos/t8.webp'
import ggst from '~/public/img/games_logos/ggst.webp'
import gbvsr from '~/public/img/games_logos/gbvsr.webp'
import avatar from '~/public/img/games_logos/avatar.webp'
import arcc from '~/public/img/arcworldtour2026-2027.webp'
import gbvsrworldtour from '~/public/img/gbvsrWorldTour2026.webp'
import xko_firstImpact from '~/public/img/2XKO_FirstImpactLogo_DarkBG.png'
import marveltokon from '~/public/img/games_logos/marveltokon.webp'
import xko_challenger from '~/public/img/2XKO_CHALLENGER_LOGO_DARKBACKGROUND.png'
import ffcotw from '~/public/img/games_logos/ffcotw.webp'
import bbcf from '~/public/img/games_logos/bbcf.webp'
import mkxl from '~/public/img/games_logos/mkxl.webp'
import mariosmashfootball from '~/public/img/games_logos/mario-smash-football-1.webp'

import { VueLenis, useLenis } from 'lenis/vue' // Also available as global imports, no need to import them manually
import { watch } from 'vue'
const localePath = useLocalePath()
import { useI18n, useLocalePath } from '#imports'
const lenisOptions = {
  // lenis options (optional)
}

const lenis = useLenis((lenis) => {
  // called every scroll
  console.log(lenis)
})

watch(
  lenis,
  (lenis) => {
    // lenis instance
    console.log(lenis)
  },
  { immediate: true }
)

const { t } = useI18n()

useSeoMeta({
  title: 'NSXC - MINDSET 26',
  ogTitle: 'NSXC - MINDSET 26',
  keywords: 'Mindset, NSXC, tournois, événement, jeux vidéo, motivation, détermination, soi, meilleur, mentalité, attitude, comportement, émotions, feeling, fihgitng games, jeux de combat, Street Fighter, Street Fighter 6, 2XKO, Riot, Tekken 8, Tekken, COTW',
  description: 'Mindset was born in 2024 with the desire to make its contribution in an ecosystem where esport is taking more and more place; bring a vision that invites introspection and consider its place within this community.',
  ogDescription: 'Mindset was born in 2024 with the desire to make its contribution in an ecosystem where esport is taking more and more place; bring a vision that invites introspection and consider its place within this community.',
  ogImage: '/img/seo-screen.webp',
  twitterTitle: 'NSXC - MINDSET 26',
  twitterCard: 'summary_large_image',
  twitterImage: 'https://nsxc.gg/img/seo-screen.webp',
  twitterSite: '@_NSxC',
  twitterCreator: '@iamarktall',
  twitterDescription: 'Mindset was born in 2024 with the desire to make its contribution in an ecosystem where esport is taking more and more place; bring a vision that invites introspection and consider its place within this community.'
})

const isContact = ref(false);
const toggleContact = (toggleValue: boolean) => {
  isContact.value = toggleValue;
  console.log("vraiaiaiai");
  
};
</script>
<style lang="scss">
@use "~/assets/mindset/css/variables";
@use '~/assets/mindset/css/section';
@use "sass:color";
@import url("~/assets/mindset/css/index.css");

.rulesPage {
    color: white;
    background-color: variables.$dark-color;
    display: flex;

    .gameSection {
      // display: flex;
      // justify-content: space-between;
      // align-items: center;

      margin-bottom: 130px;

      div:first-child {
        // display: flex;

        // img {
        //   height: 150px;
        // }
      }

        @media screen and (min-width: variables.$media-queries-desktop) {
          display: flex;
          justify-content: space-between;
          align-items: center;

          & div:first-child{
            display: block;
            order: 2;

            img {
              margin-bottom: 25px;
            }
          }
        }
    }

    img {
      width: 100%;
      margin-bottom: 15px;

      @media screen and (min-height: variables.$media-queries-tablet) {
        width: 300px;
        margin: auto;
        display: block;
      }
    }

    section {
        padding: 50px 50px 0;
        order: 2;
        width: fit-content;
    }

    h1 {
        margin-top: 0.83em;
        font-size: 2.6em;

        @media screen and (min-width: variables.$media-queries-tablet-small) {
          font-size: 3.2em
        }
    }

    h2 {
        margin-top: 0.83em;
        margin-bottom: 20px;

        @media screen and (min-width: variables.$media-queries-mobile) {
          font-size: 38px;
        }

        @media screen and (min-width: variables.$media-queries-tablet-small) {
          font-size: 48px
        }
    }

    h3 {
        margin-top: 1em;
    }

    ul li::before {
        content: "▪";
        color: variables.$main-color;
        padding-right: 10px;
    }

    table {
        color: white;

        th {
            background-color: variables.$main-color;
        }
    }

    a {
      color: variables.$link-color;

      &:hover {
          color: variables.$main-color;
      }
    }

    .sommaire {
        display: none;

        a {
          color: variables.$white;

          &:hover {
            color: variables.$main-color;
          }
        }

        @media screen and (min-width: variables.$media-queries-desktop) {
            display: block;
            background-color: rgba(0, 0, 0, 0.7);
            position: relative;
            order: 1;

            .title {
                font-size: 35px;
                font-weight: 700;
            }

            p {
                margin-bottom: 10px;
            }


            ul li {
                font-size: 14px;

                @media screen and (min-width: variables.$media-queries-desktop-xl) {
                    font-size: 16px;
                }

                @media screen and (min-height: 540px) {
                    font-size: 14px;
                }

                @media screen and (min-height: variables.$media-queries-tablet) {
                    font-size: 16px;
                }

                ul li {
                    padding-left: 13px;
                }
            }
        }
    }

    .sticky {
        position: sticky;
        padding: 0 15px;
        top: 70px;
    }

    [id]::before {
        content: '';
        display: block;
        height: 75px;
        margin-top: -75px;
        visibility: hidden;
    }

    .gameRules {
      display: flex;
      margin: 30px 0;
      justify-content: space-between;

      img {
        order: 2
      }
    }
}
</style>

