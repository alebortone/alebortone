<img src="./assets/header.svg" alt="Alexandre Bortone — Desenvolvedor Full Stack" width="100%" />

<br />

Desenvolvedor full stack na **mgCode** e estudante do 5º período de Sistemas de Informação na **UFLA**.

Trabalho com **C# / .NET** e **NestJS** no back-end e **React + TypeScript** no front, em sistemas que clínicas e academias usam todo dia. A maior parte do meu tempo hoje vai para o **mgHealth**, uma plataforma de gestão para clínicas de diagnóstico por imagem: laudos, agenda, financeiro e o visualizador de exames.

Gosto de regra de negócio bem resolvida: o laudo que não pode travar, a cobrança que não pode sair duas vezes, o dado do paciente que não pode vazar.

<br />

## O que tenho construído

### mgHealth · gestão para clínicas de imagem
`C#` `.NET` `React` `TypeScript` `PostgreSQL` `Hangfire` `Docker`

- **Fluxo de laudos e SLA**: validação com tempo de arrependimento, liberação de laudos travados e bloqueio de recálculo de SLA em estudos encerrados.
- **Trilha de auditoria**: toda ação em estudo ou laudo grava histórico, com o motivo de cada recusa e os campos que mudaram em cada edição.
- **Cobrança pelo WhatsApp**: envio de carnês pela API oficial da Meta, status de entrega por webhook, Pix reaproveitável e reenvio em massa em segundo plano com cadência.
- **Dashboard operacional**: validação × SLA por evento, com índices pensados para as consultas do painel.
- **Módulos por pacote contratado**: telas e jobs ligados conforme o plano de cada clínica; interface em três idiomas.

### Visualizador DICOM · pacote React
`React` `TypeScript` `DICOMweb` `OCR` `Vitest`

- **Modo ensino**: o médico cobre os dados do paciente gravados nos pixels da imagem e gera uma cópia anonimizada do exame para aulas.
- **OCR local** que encontra texto gravado na imagem e sugere as máscaras, com escopo por série ou por imagem e aviso quando sobra texto descoberto.
- Testes com Vitest e Testing Library, versionamento semântico e publicação no GitHub Packages.

### proFit · gestão de academias
`NestJS` `React` `TypeScript` `PostgreSQL`

- Notificações em tempo real com **Server-Sent Events**.
- Rotina de sincronização agendada com o controle de acesso e validação de reconhecimento facial na catraca.
- Relatório de acessos, controle financeiro e cadastro de alunos com validação de CPF.

<br />

## Projetos pessoais

| Projeto | O que é | Stack |
| :--- | :--- | :--- |
| **[ApiEmployee](https://github.com/alebortone/ApiEmployee)** | API de gestão de funcionários em Clean Architecture, com JWT e Repository Pattern. | `.NET` `EF Core` `PostgreSQL` `Swagger` |
| **[auth-manager](https://github.com/alebortone/auth-manager)** | Gerenciador de usuários e tarefas full stack, com autenticação JWT e rotas protegidas. | `NestJS` `TypeORM` `React` `Vite` |
| **ERP agrícola** *(privado)* | Migração de um ERP em Python para NestJS + React. | `NestJS` `React` `TypeScript` |
| **[Projetos Java · UFLA](https://github.com/alebortone/Projeitos-Java-Ufla)** | Exercícios de Programação Orientada a Objetos da faculdade. | `Java` |

<br />

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,react,nestjs,nodejs,postgres,docker,materialui,vite,java,git&theme=dark&perline=12" alt="C#, .NET, TypeScript, React, NestJS, Node.js, PostgreSQL, Docker, Material UI, Vite, Java, Git" />
</p>

<br />

## Como eu trabalho

- **Camadas separadas**: domínio, casos de uso e infraestrutura, tanto em .NET quanto em NestJS.
- **PRs pequenos**, com commits que dizem o que mudou e por quê.
- **Desenvolvimento assistido por IA** no dia a dia, com o Claude Code e um `CLAUDE.md` mantido junto com o código, para que as regras do projeto valham para quem estiver programando.

<br />

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexandre-bortone)
[![Email](https://img.shields.io/badge/Email-1f2a30?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alexandrebortone2015@gmail.com)

<sub>Perdões, MG</sub>
