# Editora de Artigos

Tudo o que estiver na pasta `app/` e for enviado para a branch `main` é publicado automaticamente no VPS HostGator (GitHub Actions → SFTP), igual ao site drpauloreismetabolica.

A publicação só envia e atualiza arquivos; nada é apagado no servidor.
`config.php` nunca é enviado (fica só no servidor, com as senhas do banco e a chave de criptografia).
`install.php` só é enviado quando pedido manualmente.

## Configuração (Settings → Secrets and variables → Actions)

Segredos (os mesmos do repositório drpauloreismetabolica):
- `FTP_SERVER`: IP ou endereço do VPS
- `FTP_USERNAME`: usuário SFTP dono do domínio/subdomínio da Editora
- `FTP_PASSWORD`: senha desse usuário
- `FTP_PORT` (opcional): padrão `22022`

Variável (aba **Variables**):
- `DEPLOY_DIR`: pasta pública da Editora no servidor, terminando com `/`
  (ex.: `/var/www/editora.drpauloreismetabolica.com.br/public/`)

## Primeira instalação

1. Rodar **Diagnóstico do servidor** (Actions) e conferir PHP 8.1+, `pdo_mysql` e a pasta de destino.
2. Criar no servidor o banco MySQL e um usuário só para ele.
3. Rodar **Publicar no servidor** manualmente marcando *Enviar também o install.php*.
4. Abrir `https://<domínio>/install.php` e concluir a instalação (gera o `config.php`).
5. Rodar **Publicar no servidor** de novo marcando *Apagar o install.php do servidor*.

Depois disso, cada push na `main` publica sozinho.

## Pendências de segurança
- HTTPS + HSTS no `.htaccess`.
- Timeout do Apache e do PHP-FPM em 900 s (gerações longas de IA).
- Backups do banco, da pasta `editora_storage` (fora da pasta pública) e do `config.php`.
