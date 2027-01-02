<p align="center">
  <img src="imagens/banner.png" alt="NetSec Password Vault: cofre de senhas para profissionais de redes e TI" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/vicentenetwork-sys/NetSec-PasswordVault-releases?label=vers%C3%A3o&color=0078D4&labelColor=1c1c1c" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?labelColor=0d1215" alt="Windows 10 e 11">
  <img src="https://img.shields.io/badge/navegador-Chrome%20%7C%20Edge-1c1c1c?labelColor=0d1215" alt="Extensão para Chrome e Edge">
  <img src="https://img.shields.io/badge/cifra-AES--256--GCM-0078D4?labelColor=0d1215" alt="AES-256-GCM">
  <img src="https://img.shields.io/badge/idioma-portugu%C3%AAs-1c1c1c?labelColor=0d1215" alt="Idioma: português">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Baixar a versão mais nova</b></a> ·
  <a href="#funções">Funções</a> ·
  <a href="#fotos">Fotos</a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#segurança">Segurança</a>
</p>

O **NetSec Password Vault** guarda as credenciais do dia a dia de quem trabalha com redes e TI: equipamentos, servidores, chaves SSH, SNMP, tokens de API e certificados. Os dados ficam cifrados no seu PC, sem mensalidade.

## Funções

| Recurso | O que faz |
|---|---|
| **Vários cofres** | Cada cofre tem a própria chave, com pastas, favoritos, busca, lixeira e histórico de cada campo. |
| **Etiquetas** | Com cor, uma dentro da outra (`cliente/acme`) e filtros combinados. |
| **Tipos de item** | Login, equipamento, servidor, chave SSH, SNMP v2 e v3, token de API, certificado, cartão de crédito, conta de banco, Wi-Fi, VPN, banco de dados, licença e nota segura. |
| **Campos do seu jeito** | Crie, renomeie, reordene e separe em seções. Cada item pode ter vários sites e endereços, com a regra de onde preencher. |
| **Modelos** | Salve um item como modelo e crie outros iguais. Você escolhe o que já vem preenchido; senhas nunca vão junto. |
| **Arquivar** | Tira um item da lista, da busca e do preenchimento, sem apagar. |
| **TOTP e gerador** | Códigos de verificação em duas etapas e gerador de senhas, com uma opção fácil de digitar para as que você digita à mão. |
| **Desbloqueio** | Senha mestra, Windows Hello ou um PIN depois dela, arquivo-chave opcional e kit de recuperação. |
| **Itens críticos** | Pedem a senha mestra de novo para mostrar ou copiar. |
| **Auditoria** | Senhas fracas, repetidas, antigas e de fábrica, SNMP public, MD5, DES, http e telnet. Tudo verificado no PC. |
| **Senhas vazadas** | Compara com a lista pública do Have I Been Pwned, só quando você clica e sem enviar a senha. O alerta fica no item até a troca. |
| **Vencimentos e trocas** | Avisa com 30, 7 e 1 dia, mesmo bloqueado. Prazo de troca por senha, e a anterior à vista até a nova ser confirmada. |
| **Registro de acessos** | Quando cada senha foi mostrada ou copiada, cifrado, por 90 dias. |
| **Sincronização** | Entre os seus PCs, por um servidor seu (na Cloudflare ou num PC em casa) ou por uma pasta do OneDrive, do Google Drive ou da rede. |
| **Cofres compartilhados** | Convide pessoas para um cofre, com permissão de editar ou só ler. Quem sai perde o acesso, e o cofre troca de chave. |
| **Controle por aparelho** | Escolha os cofres de cada PC, mande apagar o cofre de um aparelho perdido, veja quando ele confirmou e quais senhas trocar. Um prazo sem conexão pode bloquear e apagar a cópia. |
| **Etiqueta com QR** | Imprima uma etiqueta para colar no equipamento. O QR leva só um código, sem senha nem endereço. |
| **Backup e exportação** | Backup diário automático em dois lugares, com cópias semanais e mensais; exportação cifrada com senha própria ou CSV. Um teste abre o backup mais novo e confere o kit. |
| **Passkeys** | Criar e entrar em sites sem senha no Chrome e no Edge, com a chave guardada no cofre. |
| **Importação** | KeePass (XML), Bitwarden (JSON, com as passkeys), 1Password (1PUX), arquivo padrão CXF e CSV, com a conferência do que entrou e do que ficou de fora. |
| **Certificados** | Lê .pem, .crt, .cer e .pfx, confere a chave privada e lista por vencimento. Tudo no PC. |
| **Lixeira** | Restaura itens e cofres, ou apaga de vez, com o histórico, em todos os PCs. |
| **Acesso rápido** | Ctrl+Shift+Espaço, em qualquer programa, para buscar, copiar ou digitar a senha no programa que estava aberto. |
| **Extensão** | Mostra o item no campo de login no Chrome e no Edge e oferece guardar logins novos. Preenche cartões nas lojas. Gera senhas para sites, equipamentos e SNMP. |

## Fotos

As telas usam dados de exemplo.

<p align="center"><img src="imagens/item.png" alt="Um equipamento aberto no cofre" width="100%"></p>

| Painel | Auditoria de senhas |
|---|---|
| <img src="imagens/painel.png" alt="Painel"> | <img src="imagens/auditoria.png" alt="Auditoria de senhas"> |

| Editar um item (tema claro) | Escolher o tipo |
|---|---|
| <img src="imagens/item-claro.png" alt="Formulário de um item no tema claro"> | <img src="imagens/tipos.png" alt="Tela para escolher o tipo do item"> |

| Servidor e PCs | Cofre compartilhado |
|---|---|
| <img src="imagens/servidor.png" alt="Tela Servidor com os PCs conectados"> | <img src="imagens/pessoas.png" alt="Pessoas com acesso a um cofre"> |

## Instalar

1. Baixe o `NetSec-PasswordVault-Setup-<versão>.exe` na [versão mais nova](../../releases/latest).
2. Abra o arquivo. Não precisa de administrador. O instalador não tem assinatura digital, então o Windows pode avisar que o editor é desconhecido.
3. Crie a senha mestra e guarde o kit de recuperação. Sem um dos dois, ninguém consegue abrir o cofre.

### Servidor (opcional)

Para sincronizar sem OneDrive nem Google Drive e para compartilhar cofres, baixe também um dos pacotes e siga o LEIA-ME:

- `NetSec-PasswordVault-<versão>-servidor-cloudflare.zip`: na sua própria conta da Cloudflare, no plano grátis. É o mais simples.
- `NetSec-PasswordVault-<versão>-servidor-casa.zip`: num PC com Windows que fique ligado, com uma porta publicada no roteador.

Há também um zip portátil. Para conferir um arquivo baixado, compare o resultado de `Get-FileHash` com o `SHA256SUMS.txt` da versão.

## Segurança

- Tudo é cifrado com AES-256-GCM. A senha mestra passa pelo Argon2id e não é gravada.
- A extensão pede acesso a todos os sites para aparecer nos campos de login. As senhas do cofre ficam no app e só saem quando você escolhe um item.
- O servidor só guarda blocos cifrados. A senha mestra e as chaves nunca são enviadas; ele vê tamanhos, horários e quais PCs se conectam.
- O cofre bloqueia por tempo sem uso e junto com o Windows.
- O app, instalado ou portátil, procura versões novas nesta página. A partir da 1.5.0, só instala uma atualização com a assinatura do autor, além de conferir o SHA-256.
- Os ícones dos logins vêm direto de cada site, que vê o seu IP como numa visita. Dá para desligar em Configurações.
- Um programa malicioso no PC com o cofre aberto consegue ler o que o app lê. Nenhum cofre de senhas protege disso.

## Licença

© 2026 Reginaldo A. Vicente. Todos os direitos reservados.

Gratuito para uso pessoal e comercial. Não é permitido modificar, descompilar, copiar ou publicar o código-fonte, nem redistribuir versões alteradas ou vender o aplicativo. O software é fornecido "no estado em que se encontra", sem garantias.
