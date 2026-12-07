# Monitor de Bateria

Mostra a bateria dos seus periféricos sem fio numa barrinha ao lado do relógio da barra de tarefas do Windows 11.

## Download

**[Baixar MonitorBateria.exe](https://github.com/MauricioOliveir4/monitor-bateria-releases/releases/latest/download/MonitorBateria.exe)**

Não precisa instalar: abra com dois cliques. Na primeira vez o Windows pode avisar "aplicativo não reconhecido"; clique em **Mais informações** e depois em **Executar assim mesmo**.

## O que ele mostra

- Fones, earbuds, teclados e mouses Bluetooth (os que mostram bateria em Configurações > Bluetooth)
- Controle do Xbox (cabo, adaptador ou Bluetooth; em faixas aproximadas)
- Logitech: mouses, teclados e outros aparelhos em qualquer receptor (Unifying, Bolt, Lightspeed) ou ligados direto, com o nome do modelo
- HyperX Cloud III S Wireless pelo receptor USB
- DualSense, DualSense Edge e DualShock 4 (pelo cabo USB; por Bluetooth quando a Steam ou um jogo com suporte ao controle estiver aberto)
- Dell: mouses e teclados nos receptores Dell Universal e Secure Link
- Razer: mouses e teclados sem fio (dongle ou cabo)
- SteelSeries: Aerox 3, 5 e 9, Prime, Prime Mini, Rival 3 e Rival 650 Wireless
- Corsair: mouses e teclados sem fio (Dark Core, M75, Ironclaw, Harpoon, Scimitar, K57, K70, K100 e outros)
- Mais de 100 headsets (SteelSeries Arctis, Corsair, Logitech G, Audeze e outros), se o [HeadsetControl](https://github.com/Sapd/HeadsetControl/releases) estiver no PC: baixe o `headsetcontrol-windows-x86_64.exe`, renomeie para `headsetcontrol.exe` e coloque na mesma pasta do `MonitorBateria.exe`

Dell, Razer, SteelSeries e Corsair seguem protocolos descobertos pela comunidade e ainda não foram testados com os aparelhos. Se o seu não aparecer ou mostrar um valor estranho, abra uma issue com o modelo.

## Como usar

- Passe o mouse sobre a barra para ver o nome de cada aparelho.
- Clique com o botão direito para **Atualizar agora** ou **Sair**.
- A leitura é atualizada a cada minuto.
- Para abrir junto com o Windows, coloque um atalho do exe em `shell:startup` (Win + R, digite `shell:startup`).