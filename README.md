# CorthenDeck

<p align="center">
  <strong>Transforme qualquer dispositivo em um painel de atalhos profissional.</strong>
</p>

---

## Sobre

O **CorthenDeck** é um painel de atalhos remoto para Windows.

Ele permite transformar qualquer computador, notebook, celular ou tablet conectado na mesma rede em um painel semelhante a um Stream Deck, utilizando atalhos de teclado virtuais (F13 até F24 e suas combinações).

O software executa localmente no Windows e disponibiliza um painel web moderno para controle em tempo real.

---

# Recursos

- Painel Web responsivo
- Funciona em celulares, tablets e computadores, inclusive em paineis OBS.
- Compatível com jogos e softwares de transmissão no geral (OBS, vMix e.t.c)
- Atalhos F13 até F24
- Perfis independentes
  - Padrão
  - Shift
  - Ctrl
  - Alt
  - Ctrl + Shift
  - Win
- Configuração individual por botão
- Cores personalizadas
- Nome personalizado
- Alteração visual de estado
- Um botão pode alterar o estado visual de vários outros
- Aplicação residente na bandeja do Windows
- EXE único (Portable)
- Não necessita Node.js
- Configuração pelo painel

---

# Interface

O painel principal possui apenas:

- Botões
- Seleção de perfil
- Botão Editar

Ao entrar em modo de edição basta clicar em qualquer botão para configurar:

- Nome
- Nome quando ativo
- Cor do botão
- Cor Hover
- Cor quando pressionado
- Cor do texto
- Imagem de fundo
- Delay
- Tempo de pressionamento
- Botões que serão desativados quando este for pressionado

---

# Como utilizar

1. Execute o CorthenDeck.
2. O aplicativo ficará na bandeja do Windows.
3. Abra o painel pelo navegador.

Exemplo:

```
http://localhost:8721
```

Ou pelo celular:

```
http://IP_DO_COMPUTADOR:8721
```

---

# Casos de uso

- OBS Studio
- Streamlabs
- vMix
- VoiceMeeter
- Discord
- Photoshop
- Premiere
- After Effects
- Jogos
- Automações

Qualquer software que aceite atalhos de teclado.

---

# Tecnologias

- C#
- .NET 8
- HTML
- CSS
- JavaScript
- Windows Forms
- HTTP Server Local

---

# Roadmap

- [ ] Múltiplas páginas
- [ ] Pastas
- [ ] Ícones SVG
- [ ] Upload de imagens
- [ ] Exportar perfis
- [ ] Importar perfis
- [ ] Plugins
- [ ] API
- [ ] Atualização automática
- [ ] Macro Editor
- [ ] Sequência de atalhos
- [ ] Modo OBS
- [ ] MQTT
- [ ] WebSocket

---

# Licença, Código-fonte e Permissões

O **CorthenDeck** é um software proprietário desenvolvido pela **Corthen Interactive** (projeto de Ryan Marcos).

O executável é disponibilizado para uso conforme os termos definidos pelo desenvolvedor. Neste momento, **o código-fonte não é público**.

## O que é permitido

- ✅ Utilizar o software livremente.
- ✅ Compartilhar o executável original.
- ✅ Criar projetos próprios inspirados nas ideias, conceito e funcionamento do CorthenDeck.
- ✅ Desenvolver soluções semelhantes utilizando sua própria implementação.

## O que não é permitido

- ❌ Copiar integral ou parcialmente o código-fonte do CorthenDeck.
- ❌ Descompilar, modificar ou redistribuir versões modificadas do software.
- ❌ Remover créditos ou reivindicar autoria do projeto.
- ❌ Comercializar versões derivadas sem autorização.

A inspiração em funcionalidades e conceitos é bem-vinda. O que é protegido é a implementação do projeto, sua identidade e seu código.

Caso no futuro o projeto tenha uma versão Open Source ou uma API pública, isso será informado oficialmente.

© 2026 Corthen Interactive. Todos os direitos reservados.
