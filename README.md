# AWS-CloudFormation
Projeto Base: automação de infraestrutura em nuvem

Este repositório contém um exemplo bem simples de template **AWS CloudFormation**.  
O objetivo é demonstrar como automatizar a criação de uma instância EC2 usando Infraestrutura como Código (IaC).

---

## O que o template faz

O arquivo `template.json` cria uma única instância EC2 do tipo `t2.micro`, que faz parte do **Free Tier** da AWS.

---

## Recursos criados

- 1 instância **EC2** (Amazon Linux 2)
- Tipo: `t2.micro`
- AMI padrão: `ami-0c02fb55956c7d316` (região us-east-1)

---

## ⚙️ Como usar

1. Faça login no **AWS Management Console**.  
2. Vá até o serviço **CloudFormation**.  
3. Clique em **Create stack → With new resources (standard)**.  
4. Faça upload do arquivo `template.json`.  
5. Avance até **Create stack**.  
6. Após alguns minutos, sua instância EC2 estará criada.


---

## 💡 Observações

- O **AMI ID** (`ami-0c02fb55956c7d316`) é válido na região **us-east-1**.  
  Caso use outra região, substitua por um AMI compatível com **Amazon Linux 2**.  
- Este exemplo é apenas para fins de prática e aprendizado.

---

## 🧠 Conceitos praticados

- Infraestrutura como Código (IaC)
- Criação de recursos automatizados com CloudFormation
- Provisionamento de EC2 com JSON

---

## ✨ Autor

Exemplo criado como parte de um estudo prático de **AWS CloudFormation**.
