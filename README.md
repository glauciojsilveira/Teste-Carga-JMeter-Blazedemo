# 🚀 Teste de Performance - Compra de Passagem Aérea (BlazeDemo)

Este projeto contém o script de teste de performance para o cenário de compra de passagem aérea no site do blazedemo O script foi montado para simular alta concorrência e avaliar a capacidade do servidor em atender aos critérios de aceitação rigorosos.

## 🎯 Critério de Aceitação

* **Vazão (Throughput):** Mínimo de **250 requisições por segundo (RPS)**.
* **Tempo de Resposta (90th Percentile):** Máximo de **2000 milissegundos (2.0 segundos)**.

## 🛠️ Conteúdo do Arquivo JMX

O arquivo `Test Plan Blazedemo test.jmx` contém dois Grupos de Usuários (Thread Groups):
**1. Load Test (300 Users):**
  **Threads:** 300
  **Ramp-up:** 60s
  **Duração:** 300s (5 minutos)
  **Objetivo:** Atingir e sustentar a vazão de 250 RPS.

**2. Spike Test (500 Users):** (Desabilitado por padrão)
  **Threads:** 500
  **Ramp-up:** 5s
  **Objetivo:** Simular um pico de carga repentino.

## ▶️ Instruções de Uso e Execução no JMeter

### 1. Importar o Script

   **Inicie o JMeter:** Navegue até a pasta `bin` da sua instalação do JMeter e execute `jmeter.bat` (Windows) ou `./jmeter.sh` (Linux/macOS).
   **Abra o JMX:** No menu principal, vá em **File (Arquivo) > Open (Abrir)** e selecione o arquivo **`Test Plan Blazedemo test.jmx`**.
   **Os relatorios estão na pasta *.Report.jmx e *.png** .

### 2. Configurar e Executar o Teste de Carga

Para rodar o teste de Carga (Load Test):

   Verifique se o **Thread Group 1: Load Test** está **habilitado** e o **Thread Group 2: Spike Test** está **desabilitado** (clique direito > Toggle).
   **Limpe Resultados:** Clique em **Run (Executar) > Clear All (Limpar Tudo)** para remover dados de execuções anteriores.
   **Inicie a Execução:** Clique no botão **Start (Iniciar)** na barra de ferramentas (ícone verde de "play").

### 3. Análise do Critério de Aceitação

O critério deve ser analisado no Listener **Aggregate Report** após a execução completa do **Load Test (5 minutos)**.

| Métrica | Critério de Aceitação | Valor da Execução | Conclusão |
| :--- | :--- | :--- | :--- |
| **Throughput (Vazão)** | Deve ser $\ge 250 / \text{segundo}$ | *(A ser preenchido)* | *(A ser preenchido)* |
| **90th Percentile (p90)** | Deve ser $\le 2000 \text{ ms}$ | *(A ser preenchido)* | *(A ser preenchido)* |

### 4. Relatório e Conclusão (Pós-Execução)

**Conclusão sobre o Critério de Aceitação:**

> **O critério de aceitação foi/não foi SATISFATÓRIO.**
>
> **Motivos:** (Preencher após a execução)
> **Vazão:** O sistema atingiu/falhou em atingir a vazão de 250 RPS. Se falhou, isso indica que o servidor ou a infraestrutura não escalam adequadamente para o número de usuários simulados.
> **Latência (p90):** O tempo de resposta para 90% dos usuários foi de \[X ms]. Se este valor for maior que 2000 ms, há um gargalo de desempenho (ex: lentidão no banco de dados, código ineficiente) que precisa ser investigado.

## ⚠️ Considerações Pertinentes

**Correlação:** O script depende dos **Extratores de Expressão Regular** para capturar `flightId` e `flightPrice` do `/reserve.php`. Se o teste falhar na etapa 3, verifique se a extração foi bem-sucedida no **View Results Tree**.
**Ambiente de Teste:** O teste está sendo executado contra o ambiente de demonstração público. Em testes reais, sempre use um ambiente de homologação ou *staging* para evitar impactar usuários em produção.
**Recursos da Máquina:** Para rodar 300 threads, sua máquina de execução (onde o JMeter está rodando) deve ter recursos de CPU e memória adequados. Use a execução em modo `headless` (`jmeter -n -t script.jmx -l log.jtl`) para economizar recursos.

## By Glaucio José Silveira
