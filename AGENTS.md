# AGENTS.md — toolnurse

Instruções para agentes de IA e automações neste repo.

- Leia `README.md` e `CONTRIBUTING.md` antes de mudar qualquer coisa.
- Stack: React + Vite + React Router (package.json).
- Commits e títulos de PR em Conventional Commits (`tipo(escopo): descrição`);
  um PR = uma mudança revisável, com prova (teste/CI) no corpo.
- Não invente comando, feature, métrica ou URL: derive do manifesto/código
  ou declare a lacuna.
- Nunca versione segredo nem dado pessoal/de saúde/financeiro; `.env` fica
  fora do Git e chaves novas entram documentadas (nome, sem valor).
- Não toque em deploy, billing ou ambiente de produção sem autorização
  explícita registrada; docs/config em PR próprio, código em PR separado.
- Versão é do release-please; não edite versão nem CHANGELOG na mão.
