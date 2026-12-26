# SH-ModLoader

Mod loader para o Square Hammer (BETA). O jogo original não é alterado: ele continua abrindo como sempre, com os
próprios mundos e personagens.

## [⬇ Baixar o instalador](https://github.com/Diniz-s-flavio/smModloader/raw/main/SHModLoader.exe)

Para Windows 10 ou 11 de 64 bits.

1. Tenha o Square Hammer instalado e ativado neste computador.
2. Abra o `SHModLoader.exe` baixado e aperte Enter. Ele baixa o resto, cria um atalho na área de trabalho e abre o jogo com mods.
   Se o Windows mostrar "O Windows protegeu o computador", é porque o programa não tem assinatura digital: clique em
   *Mais informações* e *Executar assim mesmo* se você confia nele.
3. Nas próximas vezes, use o atalho **SH-ModLoader**.
4. Para instalar um mod, use o botão "mods" do menu principal e depois "Abrir pasta". Ponha ali a pasta do mod e reabra o jogo.

Prefere não instalar? Baixe o [zip](https://github.com/Diniz-s-flavio/smModloader/archive/refs/heads/main.zip), extraia em uma
pasta onde você possa gravar e abra o `SHModLoader.exe` dela.

Não precisa instalar o .NET nem o git. O loader procura atualizações ao abrir e se atualiza sozinho.
Instale só mods de pessoas de confiança: um mod de código tem acesso ao computador inteiro.

## Onde ficam as coisas

| O quê | Onde |
|---|---|
| Loader e mods | `%LocalAppData%\Programs\SH-ModLoader` |
| Mundos, personagens, logs e `modloader.json` | `%AppData%\Squarehammer_ModLoader` |
| Cópia do jogo com os mods (cerca de 240 MB) | `%LocalAppData%\SH-ModLoader\instancia` |

Para desligar as atualizações, ponha `"ProcurarAtualizacoes": false` em `modloader.json`.

Para remover, apague essas pastas e o atalho. Os mundos com mods ficam em `%AppData%\Squarehammer_ModLoader`: guarde essa pasta se quiser mantê-los.

Projeto de fã, sem ligação oficial com o Square Hammer.
