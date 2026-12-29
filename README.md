# Chamados TI

Aplicativo **gratuito** de chamados para equipes de TI, criado para registrar atendimentos de forma rápida, acompanhar o histórico e apoiar a análise da operação de suporte.

Acesse a versão publicada: https://telmo-br.github.io/chamados/

## Funcionalidades

- Registro de atendimentos com número do ticket, data/hora, técnico, solicitante, telefone, setor, local e ativo/equipamento.
- Classificação por categoria, impacto, urgência e prioridade, com campos de causa raiz, tempo de atendimento, resolução no primeiro contato (FCR) e validação.
- Histórico de chamados em tabela para consulta dos atendimentos registrados.
- Indicadores e gráficos por categoria e prioridade para acompanhar a demanda.
- Resumo do atendimento para compartilhamento por WhatsApp/SMS.
- Exportação dos registros em CSV.
- Estrutura de PWA, com `manifest.json` e `pwabuilder-sw.js`, para uso como aplicativo web.
- Armazenamento local no navegador, sem necessidade de servidor para o uso básico.

> Atenção: como os dados ficam armazenados localmente no navegador, faça exportações periódicas em CSV e evite registrar informações sensíveis desnecessárias.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Chart.js para gráficos
- Local Storage para persistência local
- PWA (manifest e service worker)

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.
3. Comece a registrar os atendimentos.

Também é possível usar diretamente a versão publicada no GitHub Pages: https://telmo-br.github.io/chamados/

## Autor

Desenvolvido por [Telmo Pereira](https://github.com/telmo-br), Analista de Redes.

## Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
