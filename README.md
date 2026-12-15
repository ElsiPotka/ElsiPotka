<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Cinzel&weight=600&size=22&duration=3200&pause=1400&color=D9B56A&center=true&vCenter=true&width=720&lines=Chasing+purple+sectors+in+production;p99+is+the+only+lap+time+that+counts;Rest+at+the+bonfire.+Run+EXPLAIN.+Try+again.;4%2C016+queries+%E2%86%92+118.+Git+gud%2C+ORM.;Profiling+by+day%2C+trail-braking+by+night;Box%2C+box.+OPcache+on." alt="Chasing purple sectors in production">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/based_in-Tirana,_Albania-d9b56a?style=for-the-badge&labelColor=0b0a09" alt="Based in Tirana, Albania">
  <a href="https://github.com/nebulaltd"><img src="https://img.shields.io/badge/on_track-SMIP_·_ATD_×_Nebula-d9b56a?style=for-the-badge&labelColor=0b0a09" alt="Working on SMIP with ATD and partner Nebula"></a>
  <img src="https://img.shields.io/badge/upstream-Fiber_·_fasthttp-a64dff?style=for-the-badge&labelColor=0b0a09" alt="Upstream contributor to Fiber and fasthttp">
</p>

### 🔥 The bonfire

Backend engineer. Since 2024 I've worked on **SMIP**, Albania's national school-management platform, at the point where code meets production: query plans, caches, queues, replicas, backups, and the government integrations the platform runs on. I started out running servers and networks, so I still debug from the infrastructure up.

Same loop in the sim rig: find the slow sector, fix it, go again.

### 🏁 Fastest laps · merged upstream

| | Track | Lap | Delta |
|:-:|---|---|:-:|
| 🟪 | `gofiber/fiber` | [#4807](https://github.com/gofiber/fiber/pull/4807) · media-type parameter parsing, with regression and differential fuzz tests | **−47 to −49%** |
| 🟩 | `gofiber/fiber` | [#4822](https://github.com/gofiber/fiber/pull/4822) · limiter: three fewer heap allocations per admitted request | **−13 to −16%** |
| 🟩 | `valyala/fasthttp` | [#2527](https://github.com/valyala/fasthttp/pull/2527) · typed `ErrNoReusePort` restored when `SO_REUSEPORT` is unsupported | 🔧 fix |

<sub>🟪 purple sector: fastest overall. Deltas are each PR's own benchmark.</sub>

### ⚔️ Bosses felled

| Boss | Before | After | Weapon |
|---|:-:|:-:|---|
| **The CPU Furnace** · primary web server | 60–70% CPU | **stable 4–10%** | OPcache, shared Garnet cache, loading only the Eloquent data a request needs |
| **The N+1 Hydra** · hot endpoints | 7,000+ queries per request | **felled** | eager loading, only the queries a request needs |
| **The Club Placement Swarm** · 20 students into after-school clubs | 4,016 queries | **118** | same treatment, measured locally |
| **The Report Colossus** · reporting | on the primary | **read replica** | tuned aggregation, indexes, lock-guarded cache rebuilds |
| **The Backup Wraith** · disaster recovery | - | **full restore validated** | consistent, checksummed snapshots and continuous binlog archiving |
| **The Slow Test Warden** · test suite | 6 s DB init per process | **0.16 s** | - |
| **The Gatekeeper** · e-Albania and AKSHI | - | **integrated** | government APIs, queued document delivery with retries |

<p align="center">
  <img src="assets/felled.svg" width="100%" alt="N+1 queries felled. CPU furnace felled. New purple sector. Slow tests felled. Backup wraith felled.">
</p>

### 🎒 Loadout

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,go,py,fastapi,ts,nestjs,powershell&theme=dark" alt="PHP, Laravel, Go, Python, FastAPI, TypeScript, NestJS, PowerShell">
  <br>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,redis,docker,linux,windows,nginx,aws,githubactions,prometheus,grafana&theme=dark" alt="MySQL, PostgreSQL, Redis, Docker, Linux, Windows Server, NGINX, AWS, GitHub Actions, Prometheus, Grafana">
</p>

<p align="center"><sub>Also in the inventory: Garnet · Podman · IIS · Pest · PHPStan · k6 · Loki · profiling, benchmarks and fuzzing</sub></p>

### 🗡️ Side quests

- [**FocusRead**](https://github.com/ElsiPotka/FocusRead): upload a PDF and read it a few words at a time at a chosen WPM, to train focus and reading speed.

### 🏁 Racing line

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ElsiPotka/ElsiPotka/output/racing-line-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ElsiPotka/ElsiPotka/output/racing-line-light.svg">
    <img src="https://raw.githubusercontent.com/ElsiPotka/ElsiPotka/output/racing-line-dark.svg" width="100%" alt="Contribution graph as a snake taking the racing line">
  </picture>
</p>

<p align="center"><sub>🏁 See you on the next lap.</sub></p>
