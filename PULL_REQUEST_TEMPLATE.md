# Pull request template

Melhorias e correções no GhostText Pro (index.html)

### O que foi alterado
- Correções no comportamento do select de caracteres invisíveis (preservação do valor real)
- Contagem de espaços/linhas/unicode aprimorada
- Melhoria na exportação JSON do diagnóstico
- Melhoria no inspetor Unicode
- Adição de atalhos de teclado (Ctrl/Cmd):
  - Ctrl/Cmd+Enter — analisar
  - Ctrl/Cmd+S — salvar/exportar projeto
  - Ctrl/Cmd+E — exportar projeto (mesma ação de salvar/export)
  - Ctrl/Cmd+I — abrir diálogo de importação
  - Ctrl/Cmd+G — gerar texto camuflado (stego)
  - Ctrl/Cmd+R — revelar segredo
  - Ctrl/Cmd+K — copiar diagnóstico Raio-X
  - Ctrl/Cmd+H — mostrar histórico
  - Ctrl/Cmd+Shift+X/S/N — alternar tabs (xa/ste/ni/cf preserved)

### Testes sugeridos
- Inserir/remover invisíveis, verificar contadores
- Exportar JSON de diagnóstico e validar conteúdo
- Gerar e revelar mensagem com e sem senha
- Usar atalhos em macOS e Windows

---
