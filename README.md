# 🧪 Laboratório: Configuração de Banco de Dados no Microsoft Azure

Este laboratório tem como objetivo praticar o processo de **configuração de uma instância de Banco de Dados** na plataforma Microsoft Azure.  
O repositório serve como material de apoio com **resumos, anotações e dicas práticas** para futuras implementações.

---

## 🎯 Objetivos de Aprendizagem
- Criar uma instância de Banco de Dados no Azure.
- Configurar regras de rede e firewall.
- Explorar opções de escalabilidade e segurança.
- Realizar testes de conexão.
- Consolidar o aprendizado com documentação organizada.

---

## 📌 Passo a Passo Realizado

### 1. Criação da Instância
- Acessar o **Portal Azure** (https://portal.azure.com).
- Navegar até `Criar Recurso > Banco de Dados > Banco de Dados SQL`.
- Preencher:
  - Nome do servidor
  - Usuário administrador
  - Região
  - Camada de preço (ex.: Basic, Standard, Premium)

📸 *Captura*: veja a tela em [/images/create-db-instance.png](./images/create-db-instance.png)

---

### 2. Configuração de Firewall e Rede
- Habilitar **Acesso a Serviços do Azure**.
- Adicionar IP local ao firewall para permitir conexões externas.
- Configurar regras de rede privada, se aplicável.

📸 *Captura*: veja em [/images/firewall-rules.png](./images/firewall-rules.png)

---

### 3. Conexão ao Banco
- Testar a conexão via **Azure Data Studio** ou **SQL Server Management Studio (SSMS)**.
- String de conexão disponível no portal, em *Configurações da instância > Cadeias de Conexão*.

📸 *Captura*: veja em [/images/connection-test.png](./images/connection-test.png)

---

### 4. Dicas e Boas Práticas
- Sempre utilizar **usuários específicos** para aplicações (não usar o admin principal).
- Configurar **alertas de monitoramento** para consumo de CPU/memória.
- Ativar **backup automático** e, se necessário, configurar *Geo-Replication*.
- Usar **Azure Key Vault** para armazenar credenciais de conexão.

---

## 📚 Material Extra
- [Documentação Oficial Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/)
- [Boas Práticas de Segurança em Bancos de Dados no Azure](https://learn.microsoft.com/azure/azure-sql/database/security-overview)

---

## 📂 Organização do Repositório
- `README.md`: Documento principal com resumo e guia passo a passo.
- `/images`: Capturas de tela relevantes do processo.
- `dicas.md`: Arquivo adicional com anotações e boas práticas.

---

## ✅ Conclusão
Com este laboratório, foi possível compreender o fluxo de criação e configuração de uma instância de banco de dados no Azure, desde a criação inicial até a conexão com ferramentas externas. O repositório funciona como **guia prático e material de estudo** para projetos futuros.
