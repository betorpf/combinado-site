# Site do Combinado

Página inicial, mini manual e política de privacidade do app Combinado.
https://combinado.betorpf.com.br

HTML e CSS puros, sem build, sem scripts e sem recursos externos. Os caminhos partem da raiz (`/`), então o site precisa rodar na raiz de um domínio (não funciona abrindo o arquivo direto nem em `usuario.github.io/repositorio/`).

| Endereço | Arquivo |
| --- | --- |
| `/` | `index.html` |
| `/manual/` | `manual/index.html` |
| `/privacidade/` | `privacidade/index.html` (é a URL para a ficha da Google Play) |

O CSS base está repetido no `<style>` das três páginas. Ao mudar cor ou estilo, mude nas três.

## Ver no computador

```
cd Site
python -m http.server 8000
```

Abra http://localhost:8000.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub (sugestão: `betorpf/combinado-site`).
2. Envie o conteúdo desta pasta para a raiz do repositório, na branch `main` (inclusive `CNAME` e `.nojekyll`).
3. No repositório: **Settings > Pages > Build and deployment**: "Deploy from a branch", branch `main`, pasta `/ (root)`.
4. No painel de DNS de `betorpf.com.br`, crie:

   | Tipo | Nome (host) | Valor (destino) | TTL |
   | --- | --- | --- | --- |
   | CNAME | `combinado` | `betorpf.github.io.` | padrão (ex.: 3600) |

   O destino é o usuário do GitHub, sem o nome do repositório. Não crie registro A ou AAAA para o mesmo nome. Se o DNS for o da Cloudflare, deixe o registro como "Somente DNS" até o certificado ser emitido.
5. Volte em **Settings > Pages**, confira se "Custom domain" mostra `combinado.betorpf.com.br`, espere a verificação do DNS e marque **Enforce HTTPS** (pode levar de minutos a algumas horas).
6. Recomendado, se ainda não foi feito: em **Settings da conta > Pages > Add a domain**, verifique `betorpf.com.br` com o registro TXT indicado pelo GitHub. Isso impede que outra conta use os seus subdomínios.
7. Confira que o e-mail `combinado@betorpf.com.br` existe e recebe mensagens. Ele é o canal de privacidade citado na política.

## O que atualizar quando o app avançar

A cada item do `App/PLANO.md`, troque no manual o selo `<span class="badge soon">Em breve</span>` por `<span class="badge now">Já funciona</span>` **só depois de conferir no app**, e reveja o texto. Atualize também o aviso do topo do manual ("Hoje funcionam...") e a data.

| Item do plano | Manual (`manual/index.html`) | Política (`privacidade/index.html`) |
| --- | --- | --- |
| 4. Marcar e comemorar | "O quadro do dia" (toque nos cartões), "Marcar e ganhar estrelas" | Item 4: se a biblioteca de som ou `ACCESS_NETWORK_STATE` sair, ajustar a frase |
| 5. Rotina em foco | "O quadro do dia" (rotina em foco) | |
| 6. Crianças e avatar | "Criança, rotinas e tarefas"; aviso do topo; avatar provisório | Item 2: conferir os campos pedidos |
| 7. Rotinas e tarefas | "Criança, rotinas e tarefas"; "Área dos pais" | Item 2 |
| 8. Temas | "Tablet na parede e temas"; tabela Free x Premium (nomes e quantidade de temas) | |
| 9. Descanso e tela ligada | "Tablet na parede e temas" | Item 4: conferir se apareceu alguma permissão |
| 10. Teste no tablet e revisão | Conferir o manual inteiro com o app na mão | |
| 11. Recompensas e trocas | "Recompensas e histórico" | |
| 12. Histórico | "Recompensas e histórico" | |
| 13. Backup | "Backup e apagar dados" | Itens 3 (acesso ao arquivo), 6 (o que o arquivo contém, inclusive se leva o PIN) e 8 (o arquivo salvo não some ao apagar o app) |
| 14. Voz dos pais | Acrescentar seção e linha na tabela | **Antes** de lançar: microfone, onde o áudio fica, permissão, crianças; subir a versão |
| 15. Compras | "Free e Premium" | Resumo e itens 4, 5, 8, 9, 10 e 11: trocar o futuro pelo que o app e o pacote realmente fazem e declaram |
| 16. Ficha da Play | Pôr o link da loja quando existir | Revisar com o formulário de Segurança dos dados, o FAQ de ECA Digital da ANPD e a Política para Famílias |
| 17. Revisão de release | Tirar os avisos de "em desenvolvimento" das três páginas | Conferir as permissões do APK de release (abaixo); revisar o item 9 |

Configurações > Sobre, no app, deve ligar para `/privacidade/`, atrás da área dos pais.

### Conferir as permissões antes de publicar o app

```
flutter build apk --release
<SDK do Android>/build-tools/<versao>/aapt2 dump permissions build/app/outputs/flutter-apk/app-release.apk
```

O item 4 da política precisa bater com essa lista. Esperado hoje: `ACCESS_NETWORK_STATE` (vem da biblioteca do `just_audio`) e a permissão interna `...DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (criada pelo `androidx.core`, só para o próprio app). **Não** pode aparecer `INTERNET` antes das compras.

## Ao mudar a política

Atualize "Vigente a partir de" e o número da versão no topo. Se o app passar a acessar ou enviar algo novo, a política muda antes de a versão chegar às pessoas.

## Fonte

Fraunces (`fonts/`), licença SIL Open Font License em `fonts/LICENSE-Fraunces.txt`.
