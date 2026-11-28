# Guia Prático: Gerenciamento e Otimização de IA Local (Xeon X99 + RAM ECC + OpenCode)

Este documento reúne os procedimentos técnicos para criar, modificar, gerenciar e extrair a máxima performance de modelos de linguagem locais via **Ollama** integrados ao **OpenCode** no Ubuntu.

---

## 1. Perfil do Hardware e Estratégia de Otimização

* **Processador:** Intel Xeon E5-2697A v4 (16 núcleos físicos / 32 threads, Quad-Channel).
* **Memória:** 64 GB DDR4 ECC.
* **GPU:** AMD Radeon RX 580 (8 GB VRAM).
* **Armazenamento:** HD 500 GB.
* **Sistema:** Ubuntu 26.04 LTS.

### Princípios de Performance para este Setup
1. **Arquitetura MoE (*Mixture of Experts*):** Modelos como `qwen3-coder:30b` possuem 30B de parâmetros totais, mas ativam apenas ~3.3B por token gerado. Isso entrega inteligência elevada mantendo velocidade viável na RAM/CPU.
2. **Núcleos Físicos vs. Hyper-Threading:** Em inferência via CPU, o gargalo é a largura de banda da RAM e o cache L3. Travar o Ollama em **14 a 16 threads** (núcleos físicos) evita disputa de cache causada pelo Hyper-Threading (32 threads).
3. **Proteção contra Gargalo do HD:** Como a leitura em HD mecânico é lenta para arquivos de 19+ GB, o modelo deve permanecer residente na RAM (`OLLAMA_KEEP_ALIVE=-1`) durante toda a sessão de trabalho.
4. **Modo de Pensamento (*Thinking*):** Níveis elevados de raciocínio multiplicam o total de tokens internos gerados antes da resposta visível. Use o modo *default* ou baixo para tarefas rotineiras no OpenCode e reserve o modo máximo apenas para debugging complexo.

---

## 2. Configuração Global do Serviço Ollama (`systemd`)

Para otimizar o gerenciamento de memória, cache de contexto e persistência na RAM, configure as variáveis de ambiente diretamente no serviço do Ubuntu.

### Passo a passo
1. Abra o arquivo de override do serviço:
   ```bash
   sudo systemctl edit ollama.service
   ```
2. Insira ou atualize o bloco `[Service]`:
   ```ini
   [Service]
   # Ativa Flash Attention para acelerar o processamento de contextos longos
   Environment="OLLAMA_FLASH_ATTENTION=1"

   # Comprime o cache de contexto (KV Cache) para economizar banda de RAM
   Environment="OLLAMA_KV_CACHE_TYPE=q8_0"

   # Trava nos núcleos físicos do Xeon E5-2697A v4 (deixando 2 núcleos para o SO)
   Environment="OLLAMA_NUM_THREAD=14"

   # Mantém o modelo carregado na RAM indefinidamente (evita recarga lenta do HD)
   Environment="OLLAMA_KEEP_ALIVE=-1"

   # Descomente a linha abaixo apenas se usar offload parcial na RX 580 via ROCm:
   # Environment="HSA_OVERRIDE_GFX_VERSION=8.0.3"
   ```
3. Salve, feche o editor e reinicie o serviço:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

---

## 3. Criação e Customização de Modelos (`Modelfile`)

Mantenha uma pasta organizada para armazenar seus perfis de configuração.

### Criando a estrutura
```bash
mkdir -p ~/ollama-models/qwen3-coder-opencode
cd ~/ollama-models/qwen3-coder-opencode
```

### Exemplo de `Modelfile` Recomendado
Crie o arquivo `Modelfile` com os parâmetros desejados:

```bash
cat << 'EOF' > ~/ollama-models/qwen3-coder-opencode/Modelfile
FROM qwen3-coder:30b

# Janela de contexto: 32768 (32K) para agilidade ou 65536 (64K) para projetos grandes
PARAMETER num_ctx 32768

# Divisão de processamento:
# 0  = 100% CPU + RAM Quad-Channel (menor latência de barramento)
# 12 a 18 = Híbrido RX 580 + RAM ECC
PARAMETER num_gpu 0

# Quantidade de núcleos físicos utilizados
PARAMETER num_thread 14
EOF
```

### Compilando o modelo no Ollama
Execute no terminal (fora do arquivo):
```bash
ollama create qwen3-coder-opencode -f ~/ollama-models/qwen3-coder-opencode/Modelfile
```

---

## 4. Ciclo de Modificação e Teste (Workflow)

Sempre que alterar qualquer parâmetro dentro do `Modelfile`, siga exatamente esta sequência para que o Ollama aplique as mudanças:

1. **Recompile o modelo:**
   ```bash
   ollama create qwen3-coder-opencode -f ~/ollama-models/qwen3-coder-opencode/Modelfile
   ```
2. **Descarregue a versão antiga da RAM** (obrigatório quando `OLLAMA_KEEP_ALIVE=-1` está ativo):
   ```bash
   ollama stop qwen3-coder-opencode
   ```
3. **Pré-carregue a nova versão na RAM** (evita timeout no OpenCode durante a leitura do HD):
   ```bash
   ollama run qwen3-coder-opencode "Responda apenas: OK"
   ```
   *(Após a resposta, digite `/bye` para sair do chat).*
4. **Verifique o status ativo na memória:**
   ```bash
   ollama ps
   ```
   Confirme as colunas `SIZE`, `PROCESSOR` (ex: `100% CPU` ou divisão `CPU/GPU`) e `CONTEXT`.

---

## 5. Integração com o OpenCode

Para que o modelo customizado apareça no seletor (`/models`) do OpenCode:

1. Garanta que o diretório de configuração existe:
   ```bash
   mkdir -p ~/.config/opencode
   ```
2. Configure o arquivo `~/.config/opencode/opencode.json`:
   ```bash
   cat << 'EOF' > ~/.config/opencode/opencode.json
   {
     "$schema": "https://opencode.ai/config.json",
     "provider": {
       "ollama": {
         "npm": "@ai-sdk/openai-compatible",
         "name": "Ollama",
         "options": {
           "baseURL": "http://localhost:11434/v1"
         },
         "models": {
           "qwen3-coder-opencode": {
             "name": "Qwen3 Coder 30B (Local)"
           }
         }
       }
     },
     "model": "ollama/qwen3-coder-opencode"
   }
   EOF
   ```
3. Abra o OpenCode no diretório do seu projeto (`opencode`) e utilize `/models` para alternar modelos ou ajustar o nível de esforço de pensamento.

---

## 6. Guia de Diagnóstico e Busca por Performance

Use os comandos abaixo sempre que precisar auditar gargalos ou testar ajustes finos:

| Objetivo | Comando | O que observar |
| :--- | :--- | :--- |
| **Listar modelos instalados** | `ollama list` | Confirma nomes exatos e espaço ocupado em disco. |
| **Ver alocação em tempo real** | `ollama ps` | Verifica se o modelo está na RAM, tamanho do contexto e divisão CPU/GPU. |
| **Inspecionar parâmetros ativos** | `ollama show qwen3-coder-opencode` | Valida se `num_ctx`, `num_gpu` e `num_thread` foram aplicados. |
| **Monitorar uso de RAM e Swap** | `free -h` | Garante que o modelo cabe na RAM física sem invadir o Swap do HD. |
| **Conferir velocidade da RAM** | `sudo dmidecode -t memory \| grep -iE "Configured Memory Speed:\|Size:" \| grep -v "No Module"` | Confirma se todos os pentes ECC operam na mesma frequência (ex: `2400 MT/s`). |
| **Acompanhar logs do Ollama** | `journalctl -u ollama -f` | Útil para diagnosticar erros de alocação de memória ou timeouts. |

### Tabela de Ajuste Rápido (Tuning)
* **Quer mais velocidade (`tok/s`)?** Reduza `num_ctx` (ex: de `65536` para `32768` ou `16384`), mantenha `OLLAMA_KV_CACHE_TYPE=q8_0` e reduza o nível de pensamento no OpenCode.
* **O sistema operacional está travando durante a geração?** Reduza `num_thread` de `14` para `12`.
* **Quer testar alívio na CPU usando a RX 580?** Teste valores baixos de `num_gpu` (ex: `10` ou `14`) e compare a taxa de `tok/s` contra `num_gpu 0` na mesma tarefa.
* **Precisa liberar os 64 GB de RAM sem reiniciar o PC?** Rode `ollama stop qwen3-coder-opencode`.