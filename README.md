<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/tbip-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/tbip-dark.svg">
    <img alt="Tbip" src="docs/tbip-dark.svg" width="120">
  </picture>
</p>

<p align="left"><strong>Turning Bits Into Products</strong></p>

# System Info

Mostra as informações do aparelho (bateria, temperatura, memória, armazenamento e rede) em cartões
que atualizam a cada segundo. Substitui o `System Info` do menu Tools, que mostra tudo em texto.

| Cartão | O que mostra |
|---|---|
| System | nome do aparelho, há quanto tempo está ligado e o uso do processador |
| CPU | temperatura e modelo do processador |
| Battery | carga, status (carregando ou não), temperatura, tensão e corrente |
| Memory | memória RAM e swap em uso |
| Network | conexão de rede e endereço IP |
| Storage | espaço livre no sistema e nos cartões de ROMs (`/roms`, `/roms2`) |

As barras ficam verdes até 60 %, amarelas até 85 % e vermelhas acima disso. A bateria fica amarela
abaixo de 30 % e vermelha abaixo de 15 %.

| R36S | RG52 Mini |
|---|---|
| <img src="docs/previews/R36s-info.png" alt="System Info no R36S" height="240"> | <img src="docs/previews/rg52-mini-info.png" alt="System Info no RG52 Mini" height="240"> |

## 🎮 Aparelhos

Funciona em **qualquer aparelho com dArkOS**. Em telas largas mostra os seis cartões juntos; em telas
mais quadradas divide em páginas.

## 📥 Como instalar

1. Abra a página da [última versão](https://github.com/tbipsoft/system-info/releases/latest)
   (no GitHub, é o link **Releases** na coluna da direita).
2. Em **Assets**, baixe o arquivo `system-info.tar.gz` e extraia. Dentro estão:
   - `system-info`: o programa;
   - `System Info.sh`: o script que abre o programa pelo menu;
   - `LICENSE` e `OFL-*.txt`: as licenças do app e das fontes (não precisam ir para o cartão).
3. Coloque o cartão microSD no computador. Na raiz dele, abra a pasta `roms/tools`, crie
   dentro dela uma pasta `Tbip` (se ainda não existir) e copie o programa e o script para lá.
4. Devolva o cartão ao aparelho e ligue. Abra o menu do sistema (geralmente pelo botão
   **Start**) e vá em **Options → Tools**. Se deu tudo certo, aparece a pasta **Tbip** com o
   **System Info** dentro.

## 🕹️ Como usar

| Botão | O que faz |
|---|---|
| **L / R** ou esquerda / direita | troca de página (nas telas que dividem em páginas) |
| **B**, **A** ou **Start** | sai |

🔔 Com o aparelho conectado à internet, o app avisa quando houver uma **versão nova**. Por enquanto a
atualização é manual: baixe a versão nova e substitua os arquivos na pasta `Tbip`, como em
[Como instalar](#-como-instalar).

## 💬 Encontrou um problema ou tem uma sugestão?

Se algo não funcionou no seu aparelho ou você tem uma ideia para melhorar o app,
[abra uma issue](https://github.com/tbipsoft/system-info/issues) ou mande um e-mail para
[tbipsoft@gmail.com](mailto:tbipsoft@gmail.com). Ao relatar uma falha, diga o
modelo do aparelho, a versão do app e, se possível, o que aparece em `/tmp/system-info.log`.

Também aceitamos sugestões de **novos apps**: conte o que você gostaria de ter no seu aparelho.

---

Ferramentas open source para consoles portáteis com dArkOS

A **Tbip** (*Turning Bits Into Products*, ou "transformando bits em produtos") desenvolve ferramentas **open source** para o [dArkOS](https://github.com/christianhaitian/dArkOS), sistema usado em consoles portáteis de jogos. Nosso objetivo é substituir telas de terminal e scripts por interfaces gráficas claras, feitas para usar com os botões do próprio aparelho.

Todas as ferramentas são escritas em **Rust** e usam **SDL2**. Elas identificam o aparelho automaticamente, mostram apenas o que ele possui e adaptam o layout à tela.

## 🔓 Open source

Nossos projetos são distribuídos sob a **licença MIT**. Você pode usar, estudar, modificar e redistribuir o código, inclusive em outros projetos, desde que mantenha o aviso de copyright e a licença.

🛠️ Quer compilar, testar ou fazer um fork? O [guia de desenvolvimento](docs/desenvolvimento.md) explica como o app funciona por dentro.
