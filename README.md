<h1 align="center">CX Técnico · Autorizar ONU</h1>

<p align="center">
  App para o técnico de campo de um provedor de internet: agenda de ordens de serviço, leitura da ONU pela câmera e autorização direto na OLT, integrado ao IXC Provedor.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Neon%20Postgres-00E599?style=flat-square&logo=postgresql&logoColor=black" alt="Neon">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

> **Vitrine do projeto.** Este app foi desenvolvido para uso em provedores de internet e o código-fonte é privado.
> Os prints foram feitos no **modo demonstração**, com clientes, endereços e equipamentos fictícios.

---

<p align="center">
  <img src="docs/agenda.png" width="260" alt="Agenda do técnico com as ordens de serviço do dia">
  &nbsp;
  <img src="docs/ordem-de-servico.png" width="260" alt="Detalhes da ordem de serviço">
  &nbsp;
  <img src="docs/autorizar-onu.png" width="260" alt="Autorização da ONU com mapa das CTOs">
</p>

## O problema

Para ativar a internet de um cliente, o técnico precisava ligar para o escritório, ditar o serial da ONU
e esperar alguém autorizar o equipamento no sistema do provedor. Isso tomava tempo em cada instalação.

Com o CX Técnico, o próprio técnico faz tudo pelo celular, em poucos toques.

## Como funciona

1. **Agenda do dia**: o técnico vê as ordens de serviço agendadas para ele e pode montar a rota de menor caminho no Maps ou no Waze.
2. **Ordem de serviço**: endereço, contrato, histórico e botões para ligar ou avisar o cliente pelo WhatsApp com a localização.
3. **Ler a ONU**: lê o código de barras da etiqueta pela câmera. O app reconhece sozinho qual código é o serial (SN / GPON SN) e ignora o MAC.
4. **Autorizar**: encontra a ONU pendente na OLT (Huawei ou ZTE), cria o cadastro ligado ao contrato e autoriza.
5. **Resultado**: mostra VLAN, login e senha PPPoE, potência do sinal e os dados da ONU, com botão de copiar.
6. **Finalizar a OS**: o técnico descreve o serviço, anexa fotos e a OS fecha no IXC em nome dele.

## Destaques técnicos

- **Integração com a API do IXC Provedor**: ordens de serviço, contratos, logins PPPoE, OLTs e cadastro de fibra.
- **Leitura de código de barras** no navegador com ZXing, com alternativa de tirar foto ou digitar.
- **Segurança**: senhas com scrypt, sessão assinada, bloqueio após tentativas erradas, liberação de aparelho pelo administrador e restrição por IP.
- **Multiprovedor**: cada provedor com seus usuários, configurações e integração.
- **PWA instalável**, com notificações push de OS nova e versão Android.
- **Modo demonstração** com dados fictícios, que funciona sem nenhum sistema externo.
- **Testes automatizados** com o test runner nativo do Node.

## Tecnologias

Next.js 15 · React 19 · TypeScript · Neon (PostgreSQL serverless) · Vercel Blob · Web Push · ZXing · Leaflet · Vercel

## Autor

Feito por **Marcelo Castro** · [LinkedIn](https://www.linkedin.com/in/castrox1) · [GitHub](https://github.com/castrox-dev)

---

<sub>© 2026 Marcelo Castro. Todos os direitos reservados.</sub>
