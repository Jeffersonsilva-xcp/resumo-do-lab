# resumo-do-lab
Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO

# ☁️ Laboratório Azure: Infraestrutura Híbrida com Active Directory (Windows & Linux)

Este repositório documenta a implementação prática de um ambiente corporativo híbrido no **Microsoft Azure**, integrando sistemas operacionais **Windows** e **Linux** sob um mesmo domínio **Active Directory (AD DS)**.

---

## 🎯 Objetivos do Laboratório
* Provisionar e gerenciar máquinas virtuais (IaaS) no Microsoft Azure.
* Configurar uma rede virtual isolada e gerenciar o endereçamento IP estático/privado.
* Implantar um Controlador de Domínio com **Windows Server 2019** (AD DS e DNS).
* Ingressar estações **Windows 11** e **Ubuntu Linux** no domínio Active Directory.
* Validar a comunicação interna e a autenticação centralizada entre sistemas heterogêneos.
* Explorar serviços complementares da nuvem Azure (bancos de dados gerenciados e serviços de e-mail).

---

## 🏗️ Topologia e Endereçamento de Rede

* **Rede Virtual (VNet):** `192.168.10.0/24`
* **Máscara de Sub-rede:** `255.255.255.0`
* **Servidor DNS Principal:** `192.168.10.10` (Controlador de Domínio)

| Host / VM | Sistema Operacional | Endereço IP | Função na Infraestrutura |
| :--- | :--- | :--- | :--- |
| **DC-WIN2019** | Windows Server 2019 | `192.168.10.10` | Controlador de Domínio (AD DS) e Servidor DNS |
| **CLI-WIN11** | Windows 11 | `192.168.10.20` | Estação de trabalho Windows ingressada no domínio |
| **CLI-UBUNTU** | Ubuntu Linux | `192.168.10.30` | Estação/Servidor Linux integrado ao domínio AD |

---

## ⚙️ Etapas Executadas

### 1. Provisionamento no Microsoft Azure
* Criação do Grupo de Recursos e da Rede Virtual (`192.168.10.0/24`).
* Implantação das três máquinas virtuais utilizando imagens oficiais do Azure Marketplace.
* Configuração das regras de **Network Security Group (NSG)** para permitir o tráfego interno entre as VMs e o acesso administrativo (RDP para Windows e SSH para Ubuntu).

### 2. Configuração do Windows Server 2019 (`192.168.10.10`)
* Definição do endereço IP privado fixo (`192.168.10.10`) e máscara `255.255.255.0`.
* Instalação das funções **Active Directory Domain Services (AD DS)** e **DNS Server**.
* Promoção do servidor a Controlador de Domínio com criação da nova floresta/domínio.
* Criação de Unidades Organizacionais (OUs), usuários e políticas de senha no **Active Directory Users and Computers (ADUC)**.

### 3. Ingresso do Windows 11 no Domínio (`192.168.10.20`)
* Configuração de rede apontando o **DNS Preferencial** para `192.168.10.10`.
* Teste de conectividade (`ping`) e resolução de nomes com o Controlador de Domínio.
* Ingresso da máquina no domínio e validação de login com os usuários criados no Active Directory.

### 4. Integração do Ubuntu Linux ao Domínio (`192.168.10.30`)
* Configuração da interface de rede (`192.168.10.30/24`) apontando o DNS para `192.168.10.10`.
* Sincronização de horário (NTP) para evitar falhas de autenticação Kerberos.
* Instalação dos pacotes de integração (`realmd`, `sssd`, `krb5-user`, `adcli`, `samba-common-bin`).
* Descoberta e ingresso no domínio (`realm join`) e habilitação da criação automática de diretório `/home` no primeiro login de usuários do AD.

### 5. Exploração de Serviços Adicionais no Azure
Além da camada de computação (VMs), o laboratório abordou a arquitetura de serviços complementares na nuvem:
* **Bancos de Dados no Azure:** Comparativo entre bancos instalados em VMs (IaaS) e serviços gerenciados (PaaS), como **Azure SQL Database**, **Azure Database for MySQL/PostgreSQL** e **Azure Cosmos DB**.
* **Serviços de E-mail:** Boas práticas de envio de mensagens em nuvem (restrição de SMTP direto na porta 25 em VMs e uso de serviços de relay/mensageria).

---

## 🛠️ Tecnologias Utilizadas
* **Cloud:** Microsoft Azure (Virtual Machines, Virtual Network, NSG)
* **Sistemas Operacionais:** Windows Server 2019, Windows 11, Ubuntu Linux
* **Serviços de Rede & Identidade:** Active Directory (AD DS), DNS, Kerberos, SSSD, Realmd, TCP/IP
