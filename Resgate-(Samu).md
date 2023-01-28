# 📂 Documentação do sistema de Resgate (Samu)

## 🚀 Exports: 

```lua

exports['[HS]Samu_System']:setPlayerHelp(elemento, quantidade, timer, formato) -- elemento player, quantidade remédio,  timer, formato
exports['[HS]Samu_System']:setPlayerResgate(elemento, elemento alvo, (true or false)) -- elemento player, elemento alvo, valor boleano (true - para informar que a pessoa está caida, false para informar que a pessoa está na maca)

```
## ❓Data:

```lua
local fall_data = getElementData(elemento, 'HS:derrubado') or false - Valor boleano - true informa que o player está caído e false informa que o player não está caído.
```