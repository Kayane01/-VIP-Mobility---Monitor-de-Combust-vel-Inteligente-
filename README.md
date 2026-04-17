# ⛽ VIP Mobility - Monitor de Combustível Inteligente 🇲🇿

O **VIP Mobility** é uma solução baseada em Inteligência Artificial para resolver o problema de busca por combustível (Gasolina, Diesel e Lubrificantes) em tempo real. Através de um Agente de IA integrado ao WhatsApp, motoristas podem consultar preços e disponibilidade, enquanto donos de postos atualizam seus estoques via comandos simples.

---

## 🚀 Funcionalidades Chave

- **🤖 Agente de IA Interativo:** Motoristas podem conversar em linguagem natural (ex: *"Onde tem o diesel mais barato hoje?"*) e a IA consulta o banco de dados para responder instantaneamente.
- **📍 Monitoramento em Tempo Real:** Listagem completa de postos cadastrados com preços e estado dos óleos/lubrificantes.
- **⚡ Atualização Rápida para Postos:** Comandos simplificados para que frentistas ou gerentes atualizem os preços em menos de 10 segundos.
- **📱 Otimizado para Termux:** Construído para rodar 24/7 diretamente de um dispositivo Android, garantindo baixo custo de manutenção.

---

## 🛠 Comandos do Sistema

### Para Postos de Combustível
| Comando | Descrição | Exemplo |
| :--- | :--- | :--- |
| `.posto` | Atualiza o estoque e preço do posto | `.posto Shell_Maputo 75.00 69.00 S` |
| `.ajuda` | Lista todos os comandos administrativos | `.ajuda` |

### Para Motoristas / Usuários
| Comando / Ação | Descrição |
| :--- | :--- |
| `.status` | Exibe a lista completa de todos os postos e preços atuais. |
| **Conversa Natural** | Pergunte ao bot sobre preços ou locais como se estivesse falando com um humano. |

---

## 💻 Tecnologias Utilizadas

- **Runtime:** [Node.js](https://nodejs.org/)
- **WhatsApp API:** [Baileys](https://github.com/WhiskeySockets/Baileys)
- **Inteligência Artificial:** [Groq Cloud](https://console.groq.com/) / [OpenAI](https://openai.com/) (Llama 3 / GPT-4)
- **Banco de Dados:** JSON Local (Persistente)
- **Ambiente:** [Termux](https://termux.dev/) (Android)

---

## 📦 Instalação e Execução

1. **Prepare o ambiente no Termux:**
   ```bash
   pkg update && pkg upgrade -y
   pkg install nodejs git -y