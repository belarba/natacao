# Nado do Dia 🏊

Jogo diário de natação em pixel art, para celular (toque) e computador (mouse).

Cada dia da semana tem uma modalidade:

| Dia | Modalidade | Traço |
|---|---|---|
| Segunda | 25 m Crawl | ∞ |
| Terça | 25 m Costas | círculo |
| Quarta | 25 m Peito | coração |
| Quinta | 25 m Borboleta | onda |
| Sexta | 50 m Medley | os 4 traços |
| Sábado | Revezamento | 4 estilos sorteados |
| Domingo | Águas abertas | trifólio |

## Como jogar

1. **Largada:** espere a luz verde ("VAI!") e toque (ou clique / espaço) — tocar antes queima a largada (+0,5 s).
2. **Mergulho:** segure para deslizar embaixo da água; solte quando a barra de velocidade chegar na linha.
3. **Nado:** siga a bola dourada pelo traço, no ritmo. Quanto mais sintonia, mais rápido.
4. **Sprint:** nos últimos 5 m, toque rápido em qualquer lugar da tela (ou clique / espaço).

O resultado pode ser copiado para compartilhar. Recordes e ofensiva ficam salvos no navegador.

## Rodar

É um único `index.html`, sem dependências. Abra no navegador ou publique com GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root).

## Atualizações

O jogo compara a constante `BUILD` (em `index.html`) com `version.json`, que é baixado sem cache.
Se forem diferentes, a página recarrega sozinha com `?v=<build>`, furando o cache do navegador.
**A cada publicação, aumente o mesmo valor nos dois arquivos.**
