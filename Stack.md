# Plugins & Keymaps

Lista **completa** dos plugins carregados por [lazy.nvim](https://github.com/folke/lazy.nvim) em `lua/plugins/`.

## Loader & base

| Plugin | Função |
|--------|--------|
| [folke/lazy.nvim](https://github.com/folke/lazy.nvim) | gerenciador de plugins (lazy-load) |
| [nvim-treesitter/nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) | syntax highlighting |
| [xiyaowong/transparent.nvim](https://github.com/xiyaowong/transparent.nvim) | fundo transparente |
| [windwp/windline.nvim](https://github.com/windwp/windline.nvim) | statusline (**disabled** atualmente) |
| [crispgm/nvim-tabline](https://github.com/crispgm/nvim-tabline) | tabline (buffers) |
| [echasnovski/mini.icons](https://github.com/echasnovski/mini.icons) | ícones |
| [fraso-dev/nvim-listchars](https://github.com/fraso-dev/nvim-listchars) | listchars (tab/space/eol visíveis) |

## Tema

| Plugin | Função |
|--------|--------|
| [craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim) | tema transparent + `on_highlights` custom |
| [norcalli/nvim-colorizer.lua](https://github.com/norcalli/nvim-colorizer.lua) | colorir códigos de cor (hex) |

> Regra do tema (ver `FONTES.md`): itálico em keywords/tipos/parâmetros, **sem** itálico em comentários e funções.

## Editor & texto

| Plugin | Função |
|--------|--------|
| [windwp/nvim-autopairs](https://github.com/windwp/nvim-autopairs) | fecha pares automaticamente |
| [kylechui/nvim-surround](https://github.com/kylechui/nvim-surround) | adicionar/trocar/remover surrounds |
| [numToStr/Comment.nvim](https://github.com/numToStr/Comment.nvim) | comentários |
| [m-demare/hlargs.nvim](https://github.com/m-demare/hlargs.nvim) | destaca argumentos de funções |
| [mcauley-penney/visual-whitespace.nvim](https://github.com/mcauley-penney/visual-whitespace.nvim) | mostra espaços em branco na seleção visual |
| [svban/YankAssassin.nvim](https://github.com/svban/YankAssassin.nvim) | yank p/ registro zero (não suja o `"` ) |
| [olrtg/nvim-emmet](https://github.com/olrtg/nvim-emmet) | emmet (HTML/CSS) |
| [chrisgrieser/nvim-scissors](https://github.com/chrisgrieser/nvim-scissors) | *tesoura* — editar/adicionar snippets |

## LSP & Completion

| Plugin | Função |
|--------|--------|
| [neovim/nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) | clients LSP |
| [ray-x/go.nvim](https://github.com/ray-x/go.nvim) | tooling Go (gopls, fillstruct, iferr) |
| [ray-x/lsp_signature.nvim](https://github.com/ray-x/lsp_signature.nvim) | assinatura de função em insert |
| [whynothugo/lsp_lines.nvim](https://git.sr.ht/~whynothugo/lsp_lines.nvim) | diagnostic em linha (virtual) |
| [Saghen/blink.cmp](https://github.com/Saghen/blink.cmp) | completion |
| [maxandron/goplements.nvim](https://github.com/maxandron/goplements.nvim) | implementações Go (overlay) |
| [chrisgrieser/nvim-tiny-inline-diagnostic](https://github.com/chrisgrieser/nvim-tiny-inline-diagnostic) | diagnostic inline sutil |

## Git

| Plugin | Função |
|--------|--------|
| [lewis6991/gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) | sinais no gutter + blame + quickfix |
| [tpope/vim-fugitive](https://github.com/tpope/vim-fugitive) | Git nativo (`:G`) |
| [sindrets/diffview.nvim](https://github.com/sindrets/diffview.nvim) | diff visual / file browser git |

## Busca & navegação

| Plugin | Função |
|--------|--------|
| [nvim-telescope/telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) | find_files, live_grep, git_status, branches |
| [MagicDuck/grug-far.nvim](https://github.com/MagicDuck/grug-far.nvim) | busca/substituição global |
| [otavioschwanck/arrow.nvim](https://github.com/otavioschwanck/arrow.nvim) | atalhos p/ arquivos frequentes |
| [mistweaverco/bafa.nvim](https://github.com/mistweaverco/bafa.nvim) | lista de buffers |

## Arquivos & tree

| Plugin | Função |
|--------|--------|
| [nvim-neo-tree/neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim) | file explorer |
| [stevearc/oil.nvim](https://github.com/stevearc/oil.nvim) | editar fs como buffer |
| [simrat39/outline.nvim](https://github.com/simrat39/outline.nvim) | outline de símbolos |

## UI / janelas

| Plugin | Função |
|--------|--------|
| [utilyre/barbecue.nvim](https://github.com/utilyre/barbecue.nvim) | breadcrumbs (winbar) |
| [kevinhwang91/nvim-ufo](https://github.com/kevinhwang91/nvim-ufo) | folds (LSP-aware) |
| [anuvyklack/windows.nvim](https://github.com/anuvyklack/windows.nvim) | zoom/mover janelas |
| [anuvyklack/animation.nvim](https://github.com/anuvyklack/animation.nvim) | animações (dep do windows) |
| [folke/trouble.nvim](https://github.com/folke/trouble.nvim) | lista de troubles/diagnósticos |

## Go / DAP / testes / dados

| Plugin | Função |
|--------|--------|
| [mfussenegger/nvim-dap](https://github.com/mfussenegger/nvim-dap) | depurador (DAP) |
| [igorlfs/nvim-dap-view](https://github.com/igorlfs/nvim-dap-view) | UI do DAP (buffers) |
| [vim-test/vim-test](https://github.com/vim-test/vim-test) | testes (`TestNearest`/`TestSuite`) |
| [kristijanhusak/vim-dadbod-ui](https://github.com/kristijanhusak/vim-dadbod-ui) | UI de banco de dados (SQL) |

> O DAP/Go usa `go.nvim` + `dap`; teste via `vim-test` (Nearest/Suite/Visit).

## Notes & preview

| Plugin | Função |
|--------|--------|
| [nvim-neorg/neorg](https://github.com/nvim-neorg/neorg) | notes / organização |
| [iamcco/markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim) | preview de markdown no navegador |
| [MeanderingProgrammer/render-markdown.nvim](https://github.com/MeanderingProgrammer/render-markdown.nvim) | render markdown no buffer |
| [goolord/alpha-nvim](https://github.com/goolord/alpha-nvim) | dashboard de boas-vindas |

## Extras

| Plugin | Função |
|--------|--------|
| [folke/snacks.nvim](https://github.com/folke/snacks.nvim) | utilidades (picker, notifications, etc.) |
| [christoomey/vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) | navegação entre panes tmux |
| [yorickpeterse/nvim-pqf](https://github.com/yorickpeterse/nvim-pqf) | melhorias no quickfix |
| [XXiaoA/atone.nvim](https://github.com/XXiaoA/atone.nvim) | `<leader><space>` → `:Atone` |
| [Eandrju/cellular-automaton.nvim](https://github.com/Eandrju/cellular-automaton.nvim) | `make_it_rain` (**disabled**) |

## Options (`lua/user/opt.lua`)

- `tabstop`/`shiftwidth`/`softtabstop = 2`, `expandtab`
- `relativenumber` + `number`, `signcolumn = yes`, `cursorline`
- `termguicolors`, `clipboard = unnamedplus`, `undofile`, `wrap = off`
- `splitbelow` + `splitright`, `mouse = a`, `smartcase`, `smartindent`
- `sidescrolloff = 12`, `scrolloff = 3`, `timeoutlen = 1000`

## Keymaps (`lua/user/keymaps.lua`)

| Atalho | Ação |
|--------|------|
| `<space>` | leader |
| `<leader>w` / `<leader>q` | salvar / `:bd` fechar buffer |
| `<tab>` / `<s-tab>` | tab next / previous |
| `<leader><tab>` | `:tabnew` |
| `<leader>v` | `:vsplit` |
| `<leader><space>` | `:Atone` |
| `<leader>rr` | gitsigns blame da linha |
| `<leader>re` | gitsigns → quickfix |
| `<leader>,` | GrugFar (buscar/substituir global) |
| `<leader>e` / `<leader>E` | bafa buffer list (com jump-labels) |
| `<leader>t` / `<leader>T` | TestNearest / TestSuite |
| `<leader>g` | TestVisit |
| `<leader>ss` / `<leader>sd` | GoFillStruct / GoIfErr |
| `<c-t>` | Telescope live_grep |
| `<leader>f` | Telescope find_files (dropdown) |
| `<leader>kj` / `<leader>kl` | git status / branches (Telescope) |
| `<leader>se` / `<leader>sa` | editar / adicionar snippet (scissors) |
| `gd` / `gD` / `gl` | definition / def em tab / def em vsplit |
| `K` | hover (LSP) com borda |
| `<space>bf` | formatar buffer |
| `[d` / `]d` | diagnóstico anterior / próximo |
| `<leader>o` | diagnostics → loclist |
| `<leader>lp` | `LspStop` |
| `jk` (insert) | ESC |
| `<c-d>` / `<c-u>` | rolar centralizando cursor |
| `n` / `N` | busca centralizada |
| `J` / `K` (visual) | mover linha p/ baixo / cima |
| `J` | juntar linhas mantendo cursor |
| `<leader>p` (visual) | colar sem perder o yank |
| `<leader>S` | substituir palavra sob cursor |
| `<c-h/j/k/l>` | navegar entre janelas |
| `<c-up/down/left/right>` | redimensionar janelas |
| `<A-1..7>` | ir para tab 1..7 |
| `<c-q>` | `:q` |

---
*atualizado em out/2026*