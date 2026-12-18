[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments Agora Tem um Componente Dedicado para Framer[/postlink]

{{#unless isPost}}
FastComments agora é um componente gratuito no Framer Marketplace. Arraste‑o para uma página ou um modelo de CMS, defina seu Tenant ID no painel de propriedades e publique. O componente ajusta seu tamanho ao thread de comentários e não há código para colar.
{{/unless}}

{{#isPost}}

### Novidades

FastComments agora tem um componente nativo de código Framer para adicionar comentários a um site Framer. Ele se chama `FastComments`,
e está listado como um componente gratuito no <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Você o adiciona
ao seu projeto, arrasta‑o para uma página e o configura pelo painel de propriedades. Nenhum código necessário.

Antes disso, instalar o FastComments em um site Framer significava colar um trecho HTML em um bloco Embed. O bloco Embed
do Framer tem altura fixa e não redimensiona automaticamente, por isso nosso guia antigo recomendava o widget Streaming Chat,
já que ele também tem altura fixa. O componente agora ajusta seu tamanho ao thread de comentários.

### Começando

1. Abra <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments no Framer Marketplace</a> e adicione‑lo ao seu projeto. Você também pode copiar a URL do componente e colá‑la na tela.
2. Arraste o componente para uma página, ou para o modelo de página de coleção CMS, para que cada artigo ou item CMS receba seu próprio thread automaticamente.
3. Defina **Tenant ID** no painel de propriedades. Você pode encontrar o seu <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">aqui</a>.
4. Adicione o domínio do seu site à sua conta <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">aqui</a>.
5. Publique.

A tela no editor do Framer mostra um placeholder estático. O widget ao vivo funciona no Preview e no site publicado,
e é lá que você deve verificar seu trabalho.

### O Painel de Propriedades

Tudo é configurado pelo painel de propriedades:

- **Tenant ID**: seu tenant ID do FastComments.
- **Widget**: Comments ou Streaming Chat.
- **Thread**: Per Page, que usa o caminho da página, ou Custom ID, que adiciona um campo **Thread ID**.
- **Region**: US ou EU. EU armazena seus dados na UE.
- **Dark BG**: troca o widget para texto claro, para seções escuras.
- **Locale**: por exemplo `de_de`.

### O Que Você Recebe

Os comentários são atualizados em tempo real, sem recarregar a página. A moderação de primeira passagem por IA retém spam e abusos em uma fila de revisão curta.
Não há anúncios, e não vendemos dados de audiência. Os planos começam em $0.99/mês.

### Documentação

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">O guia de instalação para Framer</a>
cobre a configuração. O código-fonte do componente está aberto sob a licença MIT no
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Experimente

Existe um <a href="https://sociable-yucca-405238.framer.app/" target="_blank">exemplo ao vivo</a> em um site Framer
publicado, caso queira vê‑lo em funcionamento antes de instalar qualquer coisa.

### Em Conclusão

Se o seu site foi construído com Framer, adicione o componente do Marketplace, defina seu Tenant ID e publique. Como sempre,
nos avise abaixo se encontrar algum problema.

Saúde!

{{/isPost}}

---