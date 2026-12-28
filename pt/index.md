# Murmel

> O Murmel é o app de ditado gratuito para Mac e Linux. Ele escreve com você em qualquer app, sem os hums e com as vírgulas no lugar.

Grátis. Para macOS 26 com Apple Silicon, também para Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/pt/

## Baixar

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## O que acontece com seus dados

- **Gravação:** É apagada depois de cada ditado, a menos que você a guarde para ouvir de novo. Se o Murmel travar, ele a usa para recuperar seu texto.
- **Janela:** Enquanto você dita, o Murmel lê o que está em volta para acertar os nomes. Nada disso é guardado, e campos de senha ficam de fora.
- **Histórico:** Fica na sua pasta de usuário. Você pode apagá-lo quando quiser.
- **Internet:** Só para baixar uma vez os modelos de voz e de IA, para procurar atualizações e quando você dita uma pesquisa na web. A busca por atualizações pode ser desativada.

## Teclas

- **Ditar:** Segure, fale, solte. O texto aparece onde está o cursor. Mac: fn. Linux: Ctrl direita.
- **Mãos livres:** Solte e continue falando. Aperte a tecla de ditado de novo para terminar. Mac: fn + Espaço. Linux: Ctrl direita + Espaço.
- **Dar um comando:** Segure e diga o que deve acontecer. “Deixe mais curto” altera seu último ditado. Mac: fn + ⌃. Linux: Ctrl direita + Ctrl esquerda.
- **Reescrever:** Selecione um texto, aperte e escolha: mais curto, mais formal ou como lista. Mac: ⌃ + ⌘ + U. Linux: Ctrl + Super + U.
- **Colar de novo:** Coloca seu último ditado em outro lugar. Mac: ⌃ + ⌘ + V. Linux: Ctrl + Super + V.
- **Nota:** Abre uma janelinha para tudo o que ainda não tem lugar. Mac: ⌃ + ⌘ + M. Linux: Ctrl + Super + M.

## Perguntas e respostas

### De que computador eu preciso?

Um Mac com Apple Silicon e macOS 26 ou mais recente. Ou Linux com glibc 2.39 ou mais recente, por exemplo Arch, Fedora ou Ubuntu a partir do 24.04. As duas versões fazem as mesmas coisas.

### Para que serve a IA?

Ela resolve os tropeços da fala, acerta o tom e altera o texto quando você pede. No Mac, o Murmel usa a Apple Intelligence ou um modelo baixado; no Linux, um modelo baixado. Ela roda só no seu computador. Sem ela, o Murmel continua tirando os vícios de linguagem e seguindo seu dicionário.

### Funciona sem internet?

Sim, depois que os modelos forem baixados. O reconhecimento de voz ocupa até 574 MB. Se você quiser a IA, são mais 3,4 ou 5,2 GB.

### Quais idiomas ele entende?

O Murmel é ajustado para português do Brasil, inglês, alemão, espanhol, francês e italiano, também nos comandos de voz e no próprio app. Você escolhe até três idiomas, e o Murmel percebe qual está falando. Ele também escreve outros, como holandês ou polonês, mas a limpeza é menos caprichada.

### Funciona mesmo em qualquer app?

O Murmel consegue inserir texto em quase todo lugar, menos em campos de senha. Pegar nomes da janela e aprender palavras novas funciona nos apps que compartilham o texto com os recursos de acessibilidade. No Linux, o Murmel também aprende em outros apps, como o Discord, acompanhando suas teclas por até dois minutos depois de inserir. Alterar o último ditado não funciona em terminais.

### Por que ele precisa de permissões?

O microfone para ouvir, e a acessibilidade para inserir o texto e perceber a tecla. Se quiser, você pode adicionar a área de transferência, para manter o que tinha copiado. No Linux, o Murmel coloca você no grupo input para perceber a tecla de ditado. Isso passa a valer para todos os programas que você abrir: eles também poderiam ler seu teclado.
