# Gestão Operacional — Gradual & Corin

Sistema web de gestão operacional dos contratos da Gradual Terceirização e da CORIN Vigilância: vistorias com check-in por GPS e checklist com fotos por item, ocorrências, eventos extras, solicitações, verificação pelo Master, painel de indicadores, metas e relatórios em PDF e CSV. Otimizado para celular.

Arquivo único (`index.html`), publicado no GitHub Pages: https://rhgradualterceirizacoes-lab.github.io/GEST-O-OPERACIONAL/

Login, usuários e dados ficam em um **projeto Firebase exclusivo** deste sistema: `gestao-operacional-e47f2`.

## Configuração (uma vez)

1. No [console do Firebase](https://console.firebase.google.com/), crie um projeto (ex.: `gestao-operacional`). O Google Analytics é opcional.
2. **Authentication › Começar › Método de login:** ative **E-mail/senha**.
3. **Firestore Database › Criar banco de dados:** modo de produção, local `southamerica-east1 (São Paulo)`.
4. **Firestore Database › Regras:** cole o conteúdo de [`firestore.rules`](firestore.rules) e clique em **Publicar** ([abrir no console](https://console.firebase.google.com/project/gestao-operacional-e47f2/firestore/rules)).
5. **Configurações do projeto › Seus apps › Web (`</>`):** registre o app e copie o objeto `firebaseConfig`.
6. Em `index.html`, `FB_CFG` traz esses valores (já preenchidos para o projeto `gestao-operacional-e47f2`).

## Acesso

- **Primeiro acesso:** a primeira pessoa a abrir o site cadastra o usuário **Master** (gerência).
- **Gerência › Usuários:** o Master cadastra cada pessoa com usuário, senha provisória (o botão **Gerar** cria uma), perfil (Master, Supervisor ou Colaborador), cargo e carteira de contratos. Ao salvar, o app mostra os dados de acesso para **copiar** ou **enviar por WhatsApp**.
- **Primeiro login:** quem entra com senha provisória é obrigado a criar uma senha própria antes de usar o app.
- **Trocar senha:** cada um troca a própria senha clicando no seu nome, no topo da tela.
- **Esqueceu a senha:** ninguém vê nem altera a senha de outra pessoa. Na ficha do usuário, o Master usa **Gerar novo acesso**: o app cria um novo usuário (ex.: `joao.silva2`) com senha provisória, e o antigo para de funcionar. Os registros antigos continuam com o nome da pessoa.
- **Bloquear:** desmarque **Acesso ativo** na ficha do usuário.
- A lista mostra a situação de cada pessoa: ativa ou bloqueada, ainda com senha provisória e o último acesso.

## Cadastro por planilha

Em **Cadastros** (e em **Gerência › Usuários**):

1. **Baixar planilha de cadastro** — gera um .xlsx com as abas *Instruções*, *Contratos*, *Escopo*, *Materiais*, *Funções* e *Usuários*, já preenchido com os cadastros atuais.
2. Edite as linhas ou inclua novas (colunas com * são obrigatórias para cadastros novos).
3. **Importar planilha** — o app mostra uma prévia de cada linha (**Novo**, **Atualizar** ou **Erro**, com o motivo). Nada é salvo até você confirmar; linhas com erro são ignoradas.

- Contratos são reconhecidos pelo nome do condomínio (ou CNPJ). Se um condomínio aparece em *Escopo* ou *Materiais*, a lista dele é substituída pela da planilha.
- Funções novas usadas no escopo entram sozinhas na lista de funções.
- Usuários novos recebem a senha provisória da planilha ou uma gerada pelo app; no fim, o app mostra os acessos criados para **copiar** ou **baixar**. Usuários existentes têm nome, perfil, cargo, telefone e contratos atualizados; a senha não muda.

## Onde ficam os dados

| Coleção | Conteúdo |
|---|---|
| `meta` | Indica quem é o Master principal |
| `usuarios` | Perfis, carteira de contratos e situação |
| `cadastros` | Contratos, empresas, funções e checklists |
| `registros` | Vistorias, ocorrências, eventos extras e solicitações |
| `pontos` | Pontos de check-in aguardando confirmação |
| `metas` | Metas mensais |
| `fotos` | Fotos comprimidas (até ~1 MB cada) |

## Limites do plano gratuito (Spark)

- **Fotos:** são comprimidas no celular (lado maior até 1600 px) e guardadas no próprio Firestore, sem Firebase Storage. Cabem cerca de 4 a 6 mil fotos no 1 GB gratuito.
- **Vídeos:** não são aceitos nesta versão, porque não cabem no banco gratuito.
- **Leituras:** o plano gratuito permite 50 mil leituras por dia. Cada abertura do app lê os registros mais recentes (até 1.000) e cada foto exibida conta como uma leitura.

## Instalar como aplicativo

O site é um aplicativo instalável (PWA), sempre no tema escuro:

- **Android e computador (Chrome/Edge):** abra o site e use **Menu › Instalar aplicativo** (ou o ícone de instalar na barra de endereço).
- **iPhone/iPad:** abra no **Safari**, toque em **Compartilhar** e em **Adicionar à Tela de Início**. O botão *Instalar aplicativo* no menu mostra o passo a passo.

Instalado, ele ganha ícone próprio, abre em tela cheia e carrega mais rápido. Login e dados continuam no Firebase e precisam de internet; o check-in por GPS pede permissão de localização na primeira vez.

Arquivos do aplicativo: `manifest.webmanifest`, `sw.js` e a pasta `icons/`.
