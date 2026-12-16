# Gravador Web R04 • LCD 2004A

Catálogo 2.18 com BUFFER-R03 e LCD 20 × 4 via PCF8574T. Todos os perfis incluem o driver, desativado inicialmente. A configuração do LCD usa uma gravação USB separada.

1. Para atualizar uma placa ESP32 clássica de 4 MB com a partição no_ota do Catálogo 2.18, faça backup e conclua os envios pendentes. Desconecte as cargas. Mantenha o perfil e a polaridade da placa. No M79 use **Atualizar — Preservar dados**. Para quatro relés use o botão R4 ou R5 correspondente à montagem. Mantenha a opção de apagar desmarcada. Instalar do zero apaga a memória.
2. Após configurar sensores e pinos, conclua a Etapa 3. Volte ao **Catálogo de sensores → Recurso • Display LCD 2004A**. Selecione endereço, intervalo e linhas, depois clique em **Salvar LCD por USB**. A porta pode reiniciar a placa. A confirmação indica gravação na NVS. A seleção inicial do painel é um exemplo.
3. Confira a leitura no display. Cada página mostra quatro medições. Leituras inválidas aparecem como dois traços. Para retirar o recurso, use **Desativar por USB** antes de desconectar.

Com a placa desligada, confira a orientação do pino 1 e a pinagem do adaptador. Para conjuntos de 5 V, use conversor bidirecional I²C de 3,3 V para 5 V e terra comum. Confira SDA e SCL gravados (padrão GPIO21 e GPIO22) e o endereço livre entre 0x20 e 0x27. O endereço inicial é 0x27. Evite 0x23 com BH1750.

A versão anterior está na branch backup/pre-lcd2004a. A validação incluiu compilação, testes simulados e inspeção de arquivos. Falta a validação em equipamento físico.

## Seleção de linhas

O painel LCD fica logo abaixo do catálogo. As opções acompanham as medições habilitadas. O painel sugere até quatro linhas até a primeira edição. Desmarcar um sensor remove suas linhas do formulário. Para aplicar a mudança à placa, salve o LCD por USB novamente. Se retirar todas as linhas, use Desativar por USB.

A prévia usa números de exemplo. O firmware atualizado mostra `Temp DHT22 25.4 °C` e `UR DHT22 68.2 %`. O símbolo de grau usa o código 0xDF do HD44780 A00 e pode variar conforme a ROM do display. As oito posições do modo DS18B20 AUTO são possíveis sondas, sem detecção pelo navegador. pH, solo e turbidez exigem calibração para exibir valores convertidos. A tensão está disponível mesmo sem calibração.
