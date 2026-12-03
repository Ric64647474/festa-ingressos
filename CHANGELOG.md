# Changelog — Festa • Ingressos

Este projeto segue o [Versionamento Semântico](https://semver.org/lang/pt-BR/) (`MAIOR.MENOR.CORREÇÃO`):

- **MAIOR**: mudança que quebra a compatibilidade (ex.: muda a estrutura dos dados no Firebase de forma que versões antigas deixem de funcionar).
- **MENOR**: funcionalidade nova, compatível com o que já existia.
- **CORREÇÃO**: conserto de erro, sem funcionalidade nova.

A versão atual vem do primeiro item da lista `CHANGELOG`, no começo do script do `index.html` (`APP_VERSION`).
Ela aparece na tela de login, no rodapé do app, na seção "Versões do app", no diagnóstico de instalação e no nome do cache do service worker.

> Observação: a numeração antiga ("versão 8", "versão 12" a "versão 16") era sequencial. As equivalências estão
> indicadas abaixo. O que veio antes da antiga versão 12 não foi detalhado versão a versão, então está reunido em 1.0.0.

## [1.9.0] — multas em aberto (atual)
### Adicionado
- Aviso em vermelho "MULTA PENDENTE", com o valor em aberto, no ingresso exportado (PNG e PDF) e na pré-visualização, quando a pessoa tem multa pendente (reconhecida pelo CPF, e-mail ou telefone).
- Seção "Multas em aberto" na tela inicial: lista de pessoas com multa pendente, em qualquer festa, e o total devido.
- Botão "Mais informações" em cada pessoa: dados dela (CPF, telefone, e-mail), todas as multas e os dados da festa e do ingresso em que cada multa foi gerada, com opção de marcar como paga.
### Alterado
- Ao registrar uma multa, o app guarda também os dados da festa e do ingresso daquele momento. Multas registradas antes mostram só o que tinham guardado.

## [1.8.0] — aviso de multa ao gerar ingresso
### Adicionado
- Ao gerar um ingresso, se o CPF, o e-mail ou o telefone tiver multa pendente, o app mostra um aviso com o valor, os motivos e regras quebradas, a festa em que a multa foi gerada e quem a registrou.
- No aviso dá para "Seguir com o ingresso" ou "Cancelar" a emissão (Cancelar mantém os dados digitados no formulário).
### Alterado
- O cartão da multa passou a mostrar a festa em que ela foi gerada, com a data.

## [1.7.0] — multas vinculadas ao convidado
### Adicionado
- Registro de multa em "Mais informações", com valor e motivo: texto livre e/ou marcando a regra da festa que foi quebrada (a lista de regras só aparece quando a festa tem regras).
- A multa fica vinculada ao CPF, ao e-mail e ao telefone do convidado e aparece em qualquer ingresso, de qualquer festa, que tenha um desses dados.
- Marcar a multa como paga (qualquer organizador) e excluir multa (só o proprietário).
- Selo "💰 multa" no dashboard quando o convidado tem multa pendente.
### Alterado
- Usa uma coleção nova no Firebase, `multas`. Antes de usar online, acrescente esta regra no Firestore (dentro de `match /databases/{database}/documents`):

```
match /multas/{id} {
  allow read, create: if logado();
  allow update: if logado()
                && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status','pagaEm','pagaPor']);
  allow delete: if dono();
}
```

## [1.6.0] — dashboard mais enxuto e "Mais informações"
### Alterado
- Dashboard sem as colunas E-mail, Tipo e Criado em, para a tabela ficar mais curta.
### Adicionado
- Botão "Mais informações" em cada ingresso, que abre uma janela com todos os dados dele: código, nome, CPF, telefone, e-mail, tipo, festa, criado em, emitido por, entrada e validado por.

## [1.5.0] — e-mail e telefone separados e regras da festa
### Alterado
- E-mail e telefone agora são campos separados e os dois são obrigatórios ao gerar o ingresso, cada um com validação de formato.
- No dashboard, a coluna Contato foi dividida em Telefone e E-mail. Ingressos antigos (que tinham um único campo "contato") continuam aparecendo na coluna certa.
### Adicionado
- Campo "Regras / termos de conduta" em cada festa. Quando preenchido, o ingresso exportado mostra o aviso "Na compra deste ingresso você concorda com os termos de conduta desta festa" e as regras abaixo dele.

## [1.4.2] — histórico de versões na tela inicial
### Corrigido
- O histórico de versões ficava dentro da tela de cada festa e não aparecia sem uma festa criada. Agora está na tela inicial, em "Versões do app", junto de "CPFs marcados" e "Usuários e níveis".
### Alterado
- Removida a aba "Versões" de dentro das festas.

## [1.4.1] — aba Versões sempre visível no celular
### Corrigido
- O menu de abas agora quebra em mais de uma linha no celular, para a aba "Versões" não ficar escondida do lado direito da tela.

## [1.4.0] — aba de versões
### Adicionado
- Aba "Versões" no app, com a versão atual e as anteriores e o que mudou em cada uma (a atual vem aberta, as outras recolhidas).
### Alterado
- A versão do app passa a ser lida do primeiro item da lista `CHANGELOG`, dentro do `index.html`. Para lançar uma versão nova, basta acrescentar um item no topo dessa lista e uma entrada neste arquivo.

## [1.3.2] — versionamento semântico
### Alterado
- Numeração passou a ser semântica, com um único `APP_VERSION` usado na tela de login, no rodapé, no diagnóstico e no cache do service worker.
- Adicionado este `CHANGELOG.md`.

## [1.3.1] — antiga versão 16
### Corrigido
- Se algo (VPN, bloqueador de anúncios) remover o link do manifesto da página, o app o recoloca sozinho, permitindo a instalação no celular.
### Alterado
- Diagnóstico de instalação mais completo: mostra as tags `<link>` da página e se o HTML recebido da rede contém o link do manifesto.

## [1.3.0] — antiga versão 15
### Adicionado
- Botão "🔧 Diagnóstico de instalação" na tela de login (manifesto, ícones, service worker, modo computador).

## [1.2.0] — antiga versão 14
### Adicionado
- App instalável (PWA): `manifest.json`, `sw.js` e ícones (192, 512 e maskable).
- Botão "⬇️ Instalar app" no login e no topo, exibido quando o navegador libera a instalação.
### Alterado
- Manifesto renomeado de `manifest.webmanifest` para `manifest.json`, para ser entregue corretamente pelo GitHub Pages.
- Service worker "rede primeiro": sempre busca a versão mais nova e só usa o cache sem internet.

## [1.1.0] — antiga versão 13
### Adicionado
- Link do local nas festas, com opções de Google Maps e Waze (gerado pelo endereço ou colado pelo organizador). Aparece como botões clicáveis no PDF do ingresso e como botões visuais no PNG.
### Alterado
- Telefone/e-mail de contato agora é obrigatório ao gerar o ingresso (com validação de formato).
- Código do ingresso passou de `FST-XXXXXX` para `FSTXXXXXX`. A portaria aceita com ou sem hífen, e os ingressos antigos continuam válidos.

## [1.0.0] — antiga versão 12 (base)
### Funcionalidades
- Várias festas simultâneas, com data obrigatória (sem data passada), horário opcional e endereço (por CEP ou digitado).
- Ingressos com QR code por convidado (nome, CPF e contato); leitura na portaria por vários organizadores ao mesmo tempo; validação bloqueada antes do dia da festa.
- Registro de quem emitiu e quem validou, usando apelido permanente definido no primeiro login.
- Login por e-mail e senha (Firebase), exigido a cada recarga; dois níveis de usuário (proprietário e administrador) com tela "Usuários".
- Dashboard geral, exclusão individual de ingressos, apagar tudo e edição dos dados da festa.
- Marcação de CPFs para blacklist.
- Antiga versão 8: removido o botão Exportar CSV e adicionada a coluna Contato no dashboard.
