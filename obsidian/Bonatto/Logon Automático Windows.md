
Avisos importantes

* Segurança: A senha do usuário será armazenada em texto claro no registro do Windows. Isso não é seguro em ambientes com múltiplos usuários ou acesso físico/administrativo ao servidor.

* Faça isso apenas em ambientes controlados e onde a segurança física e lógica já esteja protegida.

### Passos para configurar login automático

1. Pressione `Win + R`, digite `regedit` e pressione Enter.
    
2. Navegue até a chave:
        
    `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`
    
3. Altere ou crie os seguintes valores **do tipo String (`REG_SZ`)**:
	
    `AutoAdminLogon` -> `1`
    `DefaultUsername` -> `bi` (ou o nome exato do usuário)
    `DefaultPassword` -> Senha do usuário (em texto claro)
    `DefaultDomainName` -> Nome do domínio (ou nome do servidor se for local)
    
    - Para adicionar um novo valor, clique com o botão direito > `Novo` > `Valor de Cadeia de Caracteres`.
        
4. Reinicie o servidor para testar.

### Método 1: Pasta `Startup` (usuário específico)

1. Pressione `Win + R`, digite:
        
    `shell:startup`
    
    Isso abrirá a pasta de inicialização **do usuário atual**:
    
    `C:\Users\<usuário>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`
    
2. Crie um atalho para o `cmd.exe` dentro dessa pasta:
    
    - Clique com o botão direito > `Novo` > `Atalho`
    - Digite:
        
        `C:\Windows\System32\cmd.exe`
        
    - Avance, escolha um nome como `Abrir CMD`, e conclua.
        

🟡 **Observação**: Isso só funcionará após o login do usuário.