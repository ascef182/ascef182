<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:6d28d9&height=180&section=header&text=Pâm%20Ascef&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Desenvolvedora%20Full%20Stack%20·%20Next.js%20·%20Node.js%20·%20IA&descSize=18&descAlignY=60" width="100%" alt="Pâm Ascef, Desenvolvedora Full Stack" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=8B5CF6&center=true&vCenter=true&width=620&lines=SaaS+multi-tenant+do+banco+ao+front;Pagamentos+com+Stripe+em+produ%C3%A7%C3%A3o;Agentes+de+IA+com+Claude+e+RAG;Testes+e+CI+que+barram+o+merge" alt="Frases sobre o meu trabalho" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pamelaascefcazarini/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ascefpam@gmail.com)
![São Paulo](https://img.shields.io/badge/São_Paulo-híbrido_ou_remoto-6d28d9?style=for-the-badge&logo=googlemaps&logoColor=white)
![Open to work](https://img.shields.io/badge/Aberta_a_oportunidades-22c55e?style=for-the-badge)

</div>

## Sobre mim

Construo produtos web de ponta a ponta: da modelagem de dados multi-tenant ao front em Next.js, com pagamentos,
testes e CI de verdade. Tenho dois SaaS em produção cobrados com Stripe, e uso o Claude Code no dia a dia para
desenvolver com spec antes do código, revisão e testes.

```ts
const pam = {
  foco: ["Full Stack", "SaaS multi-tenant", "Agentes de IA"],
  dia_a_dia: ["Next.js", "TypeScript", "Node.js", "PostgreSQL"],
  procurando: "vaga Full Stack em São Paulo (híbrido ou remoto)",
  idiomas: ["Português (nativo)", "Inglês"],
};
```

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,nodejs,nestjs,prisma,postgres,redis&perline=9" alt="TypeScript, React, Next.js, Tailwind, Node.js, NestJS, Prisma, PostgreSQL, Redis" />
  <br />
  <img src="https://skillicons.dev/icons?i=docker,gcp,terraform,githubactions,vercel,vitest,jest,git,linux&perline=9" alt="Docker, Google Cloud, Terraform, GitHub Actions, Vercel, Vitest, Jest, Git, Linux" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/RAG_+_pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="RAG com pgvector" />
  <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
  <img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white" alt="Sentry" />
</p>

## Projetos em destaque

<table>
<tr>
<td width="50%" valign="top">

### 🧠 [OpsMind](https://github.com/ascef182/opsmind)
Plataforma de operações e vendas com agente de IA.

![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white)
![pgvector](https://img.shields.io/badge/-pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![Claude](https://img.shields.io/badge/-Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)

- Multi-tenant com Row-Level Security no Postgres
- Agente com 21 tools que nunca faz mais que o usuário
- RAG com citação, eval de IA com prompt injection
- ~1.360 testes · [como usei o Claude Code](https://github.com/ascef182/opsmind#como-usei-o-claude-code)

</td>
<td width="50%" valign="top">

### ✂️ [Bladiq](https://github.com/ascef182/aparatus-barber)
Agendamento e pagamentos para barbearias e salões.

![Next.js](https://img.shields.io/badge/-Next.js_16-000?style=flat-square&logo=nextdotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Stripe](https://img.shields.io/badge/-Stripe_Connect-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Playwright](https://img.shields.io/badge/-Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

- Isolamento de tenant em três camadas, testado contra Postgres real
- Assinatura da plataforma e repasse aos salões, webhooks idempotentes
- CI que barra o merge: audit, lint, typecheck, migrations, build, testes

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🩺 [DrAgenda](https://github.com/ascef182/drAgenda)
Gestão para clínicas médicas.

![Next.js](https://img.shields.io/badge/-Next.js_15-000?style=flat-square&logo=nextdotjs&logoColor=white)
![Drizzle](https://img.shields.io/badge/-Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Stripe](https://img.shields.io/badge/-Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)

- SaaS multi-tenant com agenda por médico e prevenção de conflitos

</td>
<td width="50%" valign="top">

### 💰 [Finance AI](https://github.com/ascef182/finance-ai)
Finanças pessoais com relatórios por IA.

![Next.js](https://img.shields.io/badge/-Next.js_16-000?style=flat-square&logo=nextdotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/-OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Clerk](https://img.shields.io/badge/-Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white)

- Dashboard com Recharts, relatórios por IA e assinatura freemium

</td>
</tr>
</table>

## No GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ascef182&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=tokyonight" alt="Estatísticas do GitHub" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ascef182&layout=compact&langs_count=6&hide_border=true&theme=tokyonight" alt="Linguagens mais usadas" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=ascef182&hide_border=true&theme=tokyonight" alt="Sequência de contribuições" />
</p>

## Formação

🎓 Pós-graduação em Desenvolvimento Full Stack
☁️ Google Cloud Security
🌱 Bacharelado em Gestão Ambiental (UFV)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6d28d9,100:0f172a&height=100&section=footer" width="100%" alt="" />
