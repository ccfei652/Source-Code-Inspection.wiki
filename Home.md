# TICKET MACHINE

**AUTOR:**  
Calebe de Paula Bianchini

**Revisores:**  
- Luiz Henrique Neves Doretto – 22.221.023-9  
- Henry Araújo – 22.121.129-5  
- Victor Martins – 22.121.088-3  

---

## 1. Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

---

### 1.1 Catálogo dos Atores

| Ator    | Descrição                          |
|---------|------------------------------------|
| Cliente | Usuário da máquina de vender bilhetes. |

---

### 1.2 Diagrama dos Casos de Uso

<img width="267" alt="Screenshot 2024-10-09 at 20 32 33" src="https://github.com/user-attachments/assets/451e96b5-7451-4cb4-9dea-2cf5a1ee7f8e">

---

### 1.3 Especificação dos Casos de Uso

#### 1.3.1 CSU01 – Inserir dinheiro

| Identificador | CSU01                        |
|---------------|------------------------------|
| Nome          | Inserir dinheiro              |
| Atores        | Cliente                       |
| Sumário       | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| Complexidade  | Médio                         |
| Regras de Negócio | N/D                       |
| Pré-condições | N/D                           |
| Pós-condição  | O valor inserido é adicionado ao saldo total disponível. |
| Pontos de Inclusão | N/D                      |
| Pontos de Extensão | N/D                      |

**Fluxo Principal**

| Ações do Ator                                      | Ações do Sistema                                 |
|----------------------------------------------------|-------------------------------------------------|
| 1. O Cliente insere uma nota de papel-moeda.       | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
|                                                    | 3. O Sistema valida a nota de papel-moeda inserida. |
|                                                    | 4. O Sistema adiciona o valor ao saldo disponível. |
|                                                    | 5. O Sistema informa que a nota de papel-moeda foi aceita. |
|                                                    | 6. O sistema informa o saldo atual. Caso de Uso é encerrado. |

**Fluxo de Exceção 1:**

| Ações do Ator                                      | Ações do Sistema                                 |
|----------------------------------------------------|-------------------------------------------------|
|                                                    | 3a. O Sistema não valida a nota de papel-moeda.  |
| 1. O Sistema devolve a nota de papel-moeda.        |                                                 |
|                                                    | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida. |
| 3. O Cliente retira a nota de papel-moeda.         |                                                 |
|                                                    | 4. Volta ao passo 6 do Fluxo Principal.          |

---

#### 1.3.2 CSU02 – Solicitar bilhete

| Identificador | CSU02                            |
|---------------|----------------------------------|
| Nome          | Solicitar bilhete                |
| Atores        | Cliente                          |
| Sumário       | Um único bilhete de transporte é impresso. |
| Complexidade  | Fácil                            |
| Regras de Negócio | N/D                          |
| Pré-condições | N/D                              |
| Pós-condição  | Um bilhete é impresso e seu valor é debitado do saldo disponível. |
| Pontos de Inclusão | N/D                         |
| Pontos de Extensão | N/D                         |

**Fluxo Principal**

| Ações do Ator                                      | Ações do Sistema                                 |
|----------------------------------------------------|-------------------------------------------------|
| 1. O Cliente solicita impressão do bilhete de transporte. | 2. O Sistema verifica o saldo e emite o bilhete. |
|                                                    | 3. O sistema informa o saldo atual. Caso de Uso é encerrado. |

**Fluxo de Exceção 1:**

| Ações do Ator                                      | Ações do Sistema                                 |
|----------------------------------------------------|-------------------------------------------------|
|                                                    | 2a. O saldo é insuficiente para emissão do bilhete. |
| 1. O Sistema informa que o saldo é insuficiente.   |                                                 |
|                                                    | 2. Volta ao passo 3 do Fluxo Principal.          |

---

#### 1.3.3 CSU03 – Solicitar troco

| Identificador | CSU03                            |
|---------------|----------------------------------|
| Nome          | Solicitar troco                  |
| Atores        | Cliente                          |
| Sumário       | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| Complexidade  | Fácil                            |
| Regras de Negócio | N/D                          |
| Pré-condições | N/D                              |
| Pós-condição  | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| Pontos de Inclusão | N/D                         |
| Pontos de Extensão | N/D                         |

**Fluxo Principal**

| Ações do Ator                                      | Ações do Sistema                                 |
|----------------------------------------------------|-------------------------------------------------|
| 1. O Cliente solicita devolução do saldo restante como troco. | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |
|                                                    | 3. O Sistema zera o valor do saldo.              |
|                                                    | 4. O sistema informa o saldo atual. Caso de Uso é encerrado. |

| Defeito   | Descrição                                                                                                                                        |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Omissão   | O sistema não possuí pré-condição de que o usuário deve ter saldo maior que zero, e além disso não exibe um fluxo secundário caso não há saldo para troco. |
| Nível de criticidade | Baixa                                       |

---

## 2. Projeto Orientado a Objetos

### 2.1 Diagrama de Classes Principal

<img width="558" alt="Screenshot 2024-10-09 at 20 33 21" src="https://github.com/user-attachments/assets/34de0365-7f5d-4fa6-9997-7e168ce4ba05">

| Defeito 1  | Descrição                                                                                                         |
|-----------|-------------------------------------------------------------------------------------------------------------------|
| Omissão   | O sistema não informa a função setSaldo para trocar o valor do saldo disponível.                                  |
| Nível de criticidade | Média                                             |


| Defeito 2       | Descrição                                                                                                         |
|----------------|-------------------------------------------------------------------------------------------------------------------|
| Fato incorreto | PapelMoeda deve ser uma classe que faz agregação com TicketMachine, sendo que o saldo do sistema é controlado por essa classe. |
| Nível de criticidade | Alta   

---

### 2.2 Diagrama de Classes de Interação

<img width="407" alt="Screenshot 2024-10-09 at 20 33 37" src="https://github.com/user-attachments/assets/a527a80b-bb52-4db4-bd38-f65ee095509b">

---

### 2.3 Diagrama de Sequência – Inserir dinheiro

<img width="441" alt="Screenshot 2024-10-09 at 20 34 11" src="https://github.com/user-attachments/assets/e3d2019b-6239-4ac5-ba83-1f47ebf83192">

| Defeito        | Descrição                                                                                  |
|----------------|--------------------------------------------------------------------------------------------|
| Fato incorreto | Sistema TicketMachine não verifica se a nota é valida antes de adicionar o saldo.           |
| Nível de criticidade | Alta                                                                                  |

---

### 2.4 Diagrama de Sequência – Solicitar bilhete

<img width="439" alt="Screenshot 2024-10-09 at 20 34 28" src="https://github.com/user-attachments/assets/e8033149-890a-4916-b300-7e393586d655">


| Defeito        | Descrição                                                                                   |
|----------------|---------------------------------------------------------------------------------------------|
| Fato incorreto | Sistema TicketMachine não verifica se há saldo antes de imprimir bilhete.                    |
| Nível de criticidade | Alta                                                                                   |

---

### 2.5 Diagrama de Sequência – Solicitar troco

<img width="566" alt="Screenshot 2024-10-09 at 20 34 41" src="https://github.com/user-attachments/assets/4f918632-78a8-4a50-8b32-eeb8cf1cbf7f">

| Defeito        | Descrição                                                                                   |
|----------------|---------------------------------------------------------------------------------------------|
| Fato incorreto | Sistema TicketMachine não verifica se há saldo antes de devolver o troco.                   |
| Nível de criticidade | Alta                                                                                   |
