# JobHunter AI

Assistente pessoal de busca de vagas em TI (segurança da informação e suporte). Feito como uma página única em HTML, sem dependências para instalar.

## O que faz
- Lê o currículo em PDF, DOCX ou TXT e separa em campos editáveis (contato, experiência, projetos, formação, competências, cursos).
- Busca vagas no Indeed, dá uma nota de compatibilidade com o currículo e mostra salário e benefícios **somente quando a vaga publica**.
- Monta um currículo sob medida para cada vaga usando apenas o que já está no seu currículo. Nada é inventado.
- Acompanha as candidaturas num quadro (Currículo pronto, Enviada, Entrevista, Recusada), com lembrete de follow-up após 7 dias.
- Filtros, busca, salvar e dispensar vagas, meta semanal e tema claro/escuro.

## Limites
- A página **não** entra no LinkedIn, no Indeed nem no Gupy e não envia candidatura sozinha. Ela prepara o PDF, abre a vaga e você envia. Depois clica em "Já enviei".
- A nota é uma estimativa por palavras-chave, não uma garantia.

## Como rodar
- **No claude.ai (completo):** publicada como artifact, usa o conector do Indeed, o banco de dados da página, o download de PDF e a IA opcional.
- **Fora do claude.ai (reduzido):** abra o `index.html` no navegador. A leitura do currículo, os campos, a nota e o quadro de candidaturas funcionam e ficam salvos no navegador (localStorage). A busca automática de vagas e o download do PDF dependem do claude.ai e ficam indisponíveis.

Nenhum dado pessoal está neste repositório: o currículo e o histórico ficam no navegador ou no banco de dados da página.
