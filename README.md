# 🌐 Sistemas Computacionais Distribuídos

Este repositório contém as implementações práticas desenvolvidas durante a disciplina de **Sistemas Distribuídos**. O foco principal é a exploração de protocolos de comunicação, concorrência e padrões de arquitetura para sistemas interconectados utilizando **Java**.

---

## 🚀 Tópicos Implementados

O repositório está organizado por módulos temáticos:

* **Chat Sockets (TCP/UDP)**: Implementação de sistemas de mensagens utilizando protocolos orientados a conexão (TCP) e datagramas (UDP).
* **Threads**: Manipulação de processos leves para execução paralela e concorrência.
* **Produtor-Consumidor**: Aplicação de padrões de sincronização de processos e áreas de memória compartilhada.
* **Multicast**: Comunicação em grupo para envio de mensagens a múltiplos destinatários simultâneos.
* **Representação Externa**: Estudos sobre serialização e formatação de dados para transmissão em rede.

---

## 🛠️ Tecnologias
* **Linguagem**: Java (100%).
* **Conceitos**: Networking (java.net), Multithreading, Sincronização e Protocolos de Rede.

---

## 📁 Estrutura do Repositório

```
Sistemas-Computacionais-Distribuidos/
├── ChatSockets/           # Chat utilizando protocolo TCP
├── ChatSocketsUDP/        # Chat utilizando protocolo UDP
├── Multicast/             # Implementação de comunicação em grupo
├── ProdutorConsumidor/    # Padrão de concorrência clássico
├── RepresentacaoExterna/  # Serialização e protocolos de dados
├── SocketsUDP/            # Fundamentos de Datagramas
└── Threads/               # Lógica de processamento paralelo
```

## 🏗️ Engenharia e Conectividade
#### As implementações refletem competências essenciais para um Desenvolvedor Java, focando em como os sistemas escalam e se comunicam em ambientes distribuídos:

#### Baixa Latência: Otimização de sockets UDP para transmissões rápidas.

#### Integridade: Uso de sockets TCP para fluxos de dados que exigem confiabilidade.

#### Gerenciamento de Recursos: Controle preciso de Threads para evitar deadlocks e condições de corrida.

## 📥 Como Explorar
#### Cada pasta contém seu próprio conjunto de classes. Para testar a maioria das aplicações de rede:

#### Compile o servidor e o cliente desejado.

#### Inicie o servidor primeiro.

#### Conecte múltiplos clientes para observar a comunicação em tempo real.

## 🐾 Repositório acadêmico focado em infraestrutura de software e comunicação entre processos.
