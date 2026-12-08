# Botões estilo macOS para o Firefox (Linux)

Tema de `userChrome.css` que transforma os três botões da janela do Firefox — minimizar, maximizar/restaurar e fechar — em "traffic lights" no estilo do macOS, mantendo-os à direita.

## O que muda

- Círculos de 16 px, com 10 px de espaço entre eles.
- Cores clássicas do macOS: vermelho para fechar, amarelo para minimizar e verde para maximizar/restaurar.
- Símbolos `×`, `−` e `+` aparecem ao passar o mouse.
- Janela sem foco: os botões ficam cinzas.
- Os botões continuam à direita e na ordem definida pelo layout do seu ambiente (minimizar, maximizar, fechar).

## Requisitos

- Firefox **140 ou superior** no Linux. A partir dessa versão o Firefox desenha os próprios botões da barra de título, o que permite estilizá-los com CSS.
- A preferência `toolkit.legacyUserProfileCustomizations.stylesheets` definida como `true`.

## Instalação

1. Abra `about:support` no Firefox e clique em **Abrir pasta do perfil** (ou copie o caminho mostrado em *Profile Directory*).
2. Crie uma pasta chamada `chrome` dentro do perfil, caso ela ainda não exista.
3. Copie o arquivo `userChrome.css` para dentro dessa pasta.
4. Abra `about:config`, procure por `toolkit.legacyUserProfileCustomizations.stylesheets` e confirme que está como `true`.
5. Feche todas as janelas do Firefox e abra novamente.

### Instalação rápida pelo terminal

```bash
PROFILE="$HOME/.mozilla/firefox/SEU_PERFIL"
mkdir -p "$PROFILE/chrome"
cp userChrome.css "$PROFILE/chrome/userChrome.css"
```

> Algumas distribuições usam um caminho diferente, como `~/.config/mozilla/firefox/SEU_PERFIL`. Confira o caminho em `about:support`.

## Personalização

As cores ficam nas variáveis no início do arquivo:

```css
--mac-close-bg: #FF605C;
--mac-min-bg: #FFBD44;
--mac-max-bg: #00CA4E;
```

O tamanho e o espaçamento também são ajustáveis:

```css
.titlebar-buttonbox {
  --titlebar-button-size: 16px;
  --titlebar-button-spacing: 5px;
  --titlebar-button-end-spacing: 10px;
}
```

### Hover

Neste tema o símbolo aparece apenas no botão sob o cursor. No macOS original os três botões compartilham o hover e mostram os símbolos juntos; para voltar a esse comportamento, troque os seletores de `:hover` de cada botão (`.titlebar-close:hover`, `.titlebar-min:hover` etc.) pelo `:hover` do container `.titlebar-buttonbox`.

## Observações

- A preferência `widget.gtk.non-native-titlebar-buttons.enabled` não tem mais efeito no Firefox 140+ e não precisa ser alterada.
- Se o Firefox estiver usando a barra de título do sistema (desenhada pelo KDE, GNOME etc.), este CSS não se aplica: os botões precisam ser desenhados pelo próprio Firefox.
- Testado com Firefox 161.0.1 no KDE Plasma (Wayland), sobre CachyOS.

## Créditos

Visual inspirado no macOS e no tema WhiteSur para KDE. Este projeto não tem vínculo com a Apple ou a Mozilla.
