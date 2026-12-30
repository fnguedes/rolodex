# Rolodex — Flutter Learning Tutorial

Um aplicativo de gerenciamento de contatos inspirado no app **Contatos do iOS**, desenvolvido como o terceiro projeto da trilha Learning da documentação oficial do Flutter.

O objetivo deste projeto foi praticar recursos mais avançados de interface do Flutter, incluindo layouts adaptáveis, listas com rolagem avançada, navegação e componentes do sistema Cupertino.

## Sobre o projeto

O Rolodex organiza contatos em grupos e apresenta uma interface no estilo iOS. O layout se adapta ao espaço disponível: em telas menores, a navegação acontece entre páginas; em telas maiores, os grupos e os detalhes podem ser exibidos lado a lado.

Os dados utilizados no tutorial são exemplos locais, preparados para demonstrar a estrutura da aplicação e seus componentes.

## Funcionalidades e recursos

- Exibição de grupos de contatos, como **All iPhone**, **Friends** e **Work**.
- Listagem de contatos organizada alfabeticamente pelo sobrenome.
- Interface construída com widgets Cupertino.
- Layout adaptável para diferentes larguras de tela usando `LayoutBuilder`.
- Navegação entre grupos e listas em telas menores usando `Navigator.push` e `CupertinoPageRoute`.
- Layout de lista e detalhes lado a lado em telas maiores.
- Rolagem avançada com `CustomScrollView` e Slivers.
- Barra de navegação expansível com campo de pesquisa usando `CupertinoSliverNavigationBar.search`.
- Atualização da interface observando mudanças nos dados com `ValueNotifier` e `ValueListenableBuilder`.
- Estrutura preparada para trabalhar com temas Cupertino, incluindo aparências clara e escura.

## Conceitos praticados

| Conceito | Aplicação no projeto |
|---|---|
| Cupertino | Construção de uma interface com aparência de iOS. |
| Modelos de dados | Classes `Contact` e `ContactGroup` para representar contatos e grupos. |
| `ValueNotifier` | Notificação de alterações na lista de grupos. |
| `ValueListenableBuilder` | Reconstrução da interface quando os dados observados mudam. |
| `LayoutBuilder` | Escolha do layout conforme o espaço disponível. |
| Layout adaptável | Diferentes experiências para telas pequenas e grandes. |
| `CustomScrollView` e Slivers | Composição de áreas roláveis e listas de contatos. |
| `Navigator.push` | Navegação entre páginas em telas menores. |
| `CupertinoPageRoute` | Transições e comportamento de navegação no estilo iOS. |
| Organização alfabética | Agrupamento dos contatos pela inicial do sobrenome. |

## Tecnologias e dependências

- [Flutter](https://flutter.dev/)
- [Dart](https://dart.dev/)
- [`cupertino_ui`](https://pub.dev/packages/cupertino_ui)
- [`cupertino_icons`](https://pub.dev/packages/cupertino_icons)

## Estrutura do projeto

A organização pode variar conforme a implementação, mas a estrutura proposta no tutorial é semelhante a esta:

```text
lib/
├── data/
│   ├── contact.dart
│   └── contact_group.dart
├── screens/
│   ├── adaptive_layout.dart
│   ├── contact_groups.dart
│   └── contacts.dart
├── theme/
└── main.dart
```

- `data/`: modelos de contatos, grupos e dados de exemplo.
- `screens/`: telas, layouts adaptáveis, listas e navegação.
- `theme/`: organização das configurações de tema, conforme a implementação.
- `main.dart`: ponto de entrada e configuração do aplicativo.

## Como executar

1. Tenha o [Flutter instalado](https://docs.flutter.dev/get-started/install).
2. Clone este repositório e entre na pasta do projeto.
3. Instale as dependências:

   ```bash
   flutter pub get
   ```

4. Execute o aplicativo em um dispositivo ou emulador:

   ```bash
   flutter run
   ```

Para testar o comportamento adaptável, execute também em uma janela de navegador ou dispositivo com largura maior e compare a disposição dos grupos e detalhes.

## Documentação de referência

Projeto desenvolvido a partir da trilha oficial do Flutter:

- [Advanced UI features — Rolodex](https://docs.flutter.dev/learn/pathway/tutorial/advanced-ui)
- [LayoutBuilder and adaptive layouts](https://docs.flutter.dev/learn/pathway/tutorial/adaptive-layout)
- [Advanced scrolling and slivers](https://docs.flutter.dev/learn/pathway/tutorial/slivers)
- [Stack-based navigation](https://docs.flutter.dev/learn/pathway/tutorial/navigation)

---

Projeto de estudo desenvolvido para praticar Flutter e Dart por meio da documentação oficial.
