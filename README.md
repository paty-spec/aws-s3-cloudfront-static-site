
# 🚀 Projeto AWS: Site Estático Seguro (S3 & CloudFront)

## 🎯 Objetivo:
Demonstrar a hospedagem de um site estático (Jogo da Memória 🧠) na AWS, seguindo as melhores práticas de DevSecOps.

## ☁️ Arquitetura e Serviços AWS:
* **Amazon S3:** Utilizado para armazenamento durável e de alta disponibilidade.
* **Amazon CloudFront (CDN):** Garante alta performance e baixa latência através de cache global.
* **IAM (OAC):** 🛡️ **Segurança Fundamental:** O bucket S3 é privado e só é acessível pela distribuição do CloudFront (OAC - Origin Access Control). O acesso público direto ao S3 é negado.

## ✅ Prova de Sucesso:
O projeto está 100% online e seguro.

-   **Link do Site (via CloudFront):** [https://d1olvuux3lmg07.cloudfront.net/]
-   **Segurança Comprovada:** Acesso direto ao S3 resulta em `Access Denied`.

## 💻 Habilidades Chave:
-   Configuração de CDN e cache.
-   Implementação de políticas de segurança (IAM/OAC).
-   Versionamento e Deploy via Git.
