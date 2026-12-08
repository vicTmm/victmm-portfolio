# Capas dos projetos

Assets copiados dos repositórios do próprio autor, preservando os arquivos originais:

- `oferta-re-cover.svg`: capa atual com nome e mascote original do Oferta Re sobre azul-marinho. Mascote de `vicTmm/oferta-re`, `web/public/brand/mascote.svg`, preservada em `oferta-re-mascote.svg` e incorporada à capa.
- `oferta-re.png`: capa anterior de `vicTmm/oferta-re`, `docs/design/oferta-re-ofertas.png`. Protótipo com dados fictícios, preservado fora da grade atual.
- `papaia-logo-creme.png`: logo de massinha enviada pelo Victor, arquivo `horizontal-creme.png`. Capa atual do Papaia, exibida sobre verde escuro.
- `papaia.png`: checkout de `papaia-software/papaia-app`, `public/site/og-papaia.png`. Capa anterior de compartilhamento do site, preservada.
- `vinky.png`: checkout de `habilitou/rewards-app`, `Design/brandkit/mascote/vinky-gatinha-estudo-02.png`. Mascote escolhida no catálogo da marca.
- `vinky-logo.svg`: mesmo repositório, `Design/brandkit/logos/vinky-escura-v01.svg`.

- `talentos-cover.svg`: composição com nome e logo usada na página pública do Colégio Paraquett. Original de `ti-colegioparaquett/talentos`, `public/logo.png`, preservado em `paraquett-logo.png`. A imagem sorridente é o arquivo efetivamente usado pelo componente `app/components/BrandLogo.vue`.
- `insurminds-cover.svg`: capa vetorial própria para o portfólio, em verde e creme, baseada no escudo com verificação do favicon de `C:/Projetos/i2a2-desafio-final/public/favicon.svg`. Não representa uma captura do produto.
- `autoquote-cover.svg`: capa vetorial própria para o portfólio, com carro e balão de conversa. Mesma família visual do InsurMinds, com fundo azul e acento verde, sem apresentar o símbolo como identidade oficial já existente.

As quatro novas capas são SVGs independentes de 1200 × 700, com textos e desenhos vetoriais. Imagens originais são incorporadas às capas para não depender de recursos externos. A marca Vinky continua composta a partir do wordmark e da mascote originais, sem redesenho. Nenhuma interface fictícia é apresentada como produto em operação.

## Galerias de produto (16/11/2026)

- Papaia: `gallery/papaia-*.png`, capturas refeitas em 08/12/2026 no modo demonstração do checkout local de `papaia-software/papaia-app` (revisão `f410be6`). Mostram início, pacientes e financeiro com dados fictícios.
- Oferta Re: `gallery/oferta-*.jpg`, capturas de `vicTmm/oferta-re/docs/design/` (portal-propostas-desktop, oferta-re-ofertas, oferta-re-contatos e oferta-re-consulta). Dados de demonstração.
- Talentos: `gallery/talentos-*.png`, capturas de 08/12/2026 do [site do Colégio Paraquett](https://www.colegioparaquett.com/talentos/trabalhe-conosco). Mostram a apresentação em desktop e celular, uma página de vaga e o cadastro de currículo com os campos vazios.
- InsurMinds: `gallery/insurminds-*.png`, capturas do checkout `C:/Projetos/i2a2-desafio-final/tmp/ui/`. Apólices fictícias, pré-preenchidas para demonstração.
- Vinky: `gallery/vinky-*.png`, aplicativo Flutter compilado do checkout `C:/Projetos/rewards-app`. Entrada, login demo e cadastro vazio. O acesso demo não abriu as áreas autenticadas nesta sessão; a galeria não representa os painéis internos.
- Clima Seguro: `gallery/clima-*.png`, aplicativo Streamlit do checkout `C:/Projetos/i2a2-desafio5`, cenário Granizo com clientes fictícios. Alertas gerados pelo modelo local, sem chamadas de IA nem envio externo. `clima-seguro-cover.svg` é uma capa editorial própria, não uma captura de tela.

As galerias usam de três a quatro capturas distintas por projeto, sem telas inventadas. Os textos ativos estão em `project-details.js`; a apresentação antiga de `case-data.js` não é mais utilizada pela página de projetos.

- `vinky-cover.svg`: composi??o proporcional ?nica de 1200 ? 700 com a logo e mascote originais incorporadas. A legenda faz parte da mesma arte, evitando sobreposi??o quando a grade muda de densidade. Substitui a montagem anterior com tr?s elementos HTML posicionados separadamente.
