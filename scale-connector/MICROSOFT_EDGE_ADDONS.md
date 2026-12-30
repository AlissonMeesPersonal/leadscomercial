# Publicação no Microsoft Edge Add-ons — Leads Comercial → Scale

## Estado verificado
- Extensão: `scale-connector/`
- Manifest V3, versão `2.7.5`.
- Scripts operacionais: `background.js` e `content.js`.
- Domínios autorizados: `https://leadscomercial.vercel.app/*` e `https://scale.26fit.com.br/*`.
- Permissões: `storage`, `tabs`, `scripting`.
- **Não enviada à loja** e **não testada no Microsoft Edge ainda**.
- Não há ícones PNG incluídos na pasta (verificar antes de montar o pacote).
- É necessário publicar a política de privacidade em URL HTTPS acessível ao público, após revisão pela organização.

## Preparar o pacote
1. Baixe o repositório ou a pasta `scale-connector` do GitHub.
2. Separe somente `manifest.json`, `background.js`, `content.js` e os ícones aprovados.
3. Valide as permissões, o nome, a descrição e o número da versão. Não inclua arquivos com dados pessoais, credenciais, planilhas, `.git` nem documentos internos.
4. Coloque o `manifest.json` na raiz do ZIP (não dentro de outra pasta).
5. Teste em `edge://extensions` > **Modo do desenvolvedor** > **Carregar sem compactação**.
6. Faça um teste completo com dados fictícios: Leads Comercial > Iniciar no Scale > seleção de unidade > preenchimento de nome/telefone > template > revisão manual do envio.

## Listagem sugerida em português
**Nome:** Leads Comercial → Scale

**Categoria:** Produtividade

**Descrição breve:**
Conecte o Leads Comercial ao Scale Sales para agilizar novas conversas e o preenchimento de templates.

**Descrição completa:**
Integração operacional destinada a profissionais autorizados que utilizam o Leads Comercial e o Scale Sales. A partir de um contato selecionado no painel, a extensão identifica a janela do Scale Sales, auxilia na escolha da unidade correspondente e preenche dados de contato e, quando disponíveis, variáveis de modelos de mensagem. O operador confere as informações antes de enviar qualquer mensagem. A extensão funciona nos sites Leads Comercial e Scale Sales; não realiza disparos autônomos de mensagens.

**Justificativas das permissões:**
- `storage`: mantém temporariamente os dados do contato escolhido enquanto o Scale abre ou troca de página.
- `tabs`: encontra ou abre a aba do Scale Sales.
- `scripting`: reinsere o script quando uma atualização ou recarga interrompe a comunicação.
- Permissões de host: limitadas aos dois endereços web necessários à integração.

**Privacidade e dados pessoais:**
Nome, telefone, unidade e dados de cobrança usados nos templates podem ser processados para preencher o Scale. Declarar corretamente a coleta/transferência de informações pessoais e financeiras conforme a classificação da Microsoft. Revisar a política de privacidade com o responsável e inserir URL pública real no Partner Center; não inventar URL.

**Suporte:** [inserir e-mail de suporte autorizado]
**Política de privacidade:** [inserir URL pública HTTPS, após publicação]
**Imagens:** [adicionar ícone quadrado mínimo 128×128 e capturas reais sem dados pessoais]

## Publicar
1. Acesse `https://partner.microsoft.com/dashboard`.
2. Entre com uma conta Microsoft de desenvolvedor e habilite o programa Microsoft Edge (sem taxa de cadastro/publicação).
3. Crie uma nova extensão, envie o ZIP, preencha descrição, imagens, dados de suporte, permissões, privacidade e disponibilidade.
4. Envie para análise. A publicação depende da aprovação da Microsoft.
5. Para atualizações, incremente a versão no manifest, teste e envie um novo ZIP.

## Atenção
Obter autorização para usar a marca 26Fit e integrar com o Scale Sales antes da distribuição. A publicação na loja não equivale à liberação de acesso aos sistemas internos.

Documentação oficial:
- https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/publish-extension
- https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/create-dev-account
- https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/port-chrome-extension
