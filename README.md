# Infraestructura Web con Ansible

Proyecto de automatización con Ansible para configurar un balanceador de carga NGINX y servidores web.

## 📋 Descripción

Este proyecto configura:
- **Load Balancer**: NGINX configurado como balanceador de carga
- **Web Servers**: Múltiples servidores web NGINX con páginas personalizadas
- **Firewall**: Configuración automática de firewalld
- **SELinux**: Configuración apropiada para conexiones de red

## 🏗️ Estructura del Proyecto
```
.
├── README.md
├── .gitignore
├── inventory.ini                 # Inventario de hosts
├── secrets.yml.example          # Plantilla para secrets (encriptado)
├── requirements.yml             # Colecciones de Ansible requeridas
├── webservers.yml               # Playbook para servidores web
├── loadbalancer.yml             # Playbook para balanceador
├── templates/
│   └── nginx.conf.j2           # Template de configuración NGINX
└── group_vars/
    └── all/
        └── vars.yml            # Variables generales (opcional)
```

## ✅ Requisitos Previos

- Ansible 2.9 o superior
- Python 3.6+
- Acceso SSH a los servidores destino
- Servidores con RHEL/CentOS/Rocky Linux 8+

## 🚀 Instalación

### 1. Clonar el repositorio
```bash
git clone <tu-repositorio>
cd <directorio-proyecto>
```

### 2. Instalar colecciones de Ansible
```bash
ansible-galaxy collection install -r requirements.yml
```

### 3. Configurar el inventario

Edita `inventory.ini` con las IPs de tus servidores:
```ini
[all:vars]
ansible_connection=ssh
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[loadbalancer]
192.168.1.10

[webservers]
192.168.1.11
192.168.1.12
```

### 4. Crear el archivo de secretos
```bash
# Copiar el ejemplo
cp secrets.yml.example secrets.yml

# Crear vault encriptado
ansible-vault create secrets.yml
```

Contenido del vault:
```yaml
ansible_user: tu_usuario
ansible_password: tu_contraseña
ansible_become_password: "{{ ansible_password }}"
```

### 5. Guardar contraseña del vault (opcional)
```bash
echo "tu_contraseña_del_vault" > .vault_pass
chmod 600 .vault_pass
```

⚠️ **Nota**: Asegúrate de que `.vault_pass` esté en `.gitignore`

## 🎯 Uso

### Verificar conectividad
```bash
ansible all -i inventory.ini -m ping -e @secrets.yml --ask-vault-pass
```

O con archivo de contraseña:
```bash
ansible all -i inventory.ini -m ping -e @secrets.yml --vault-password-file .vault_pass
```

### Configurar servidores web
```bash
ansible-playbook -i inventory.ini webservers.yml -e @secrets.yml --ask-vault-pass
```

### Configurar balanceador de carga
```bash
ansible-playbook -i inventory.ini loadbalancer.yml -e @secrets.yml --ask-vault-pass
```

### Ejecutar todo
```bash
ansible-playbook -i inventory.ini webservers.yml loadbalancer.yml -e @secrets.yml --ask-vault-pass
```

### Usar archivo de contraseña del vault
```bash
ansible-playbook -i inventory.ini webservers.yml -e @secrets.yml --vault-password-file .vault_pass
```

## 🔧 Comandos Útiles

### Validar sintaxis
```bash
ansible-playbook --syntax-check webservers.yml
ansible-lint webservers.yml
```

### Dry-run (modo check)
```bash
ansible-playbook -i inventory.ini webservers.yml -e @secrets.yml --ask-vault-pass --check
```

### Ejecutar solo tareas específicas
```bash
# Solo instalar paquetes
ansible-playbook -i inventory.ini webservers.yml -e @secrets.yml --ask-vault-pass --tags packages

# Solo configuración
ansible-playbook -i inventory.ini webservers.yml -e @secrets.yml --ask-vault-pass --tags config
```

### Gestión del Vault
```bash
# Ver contenido del vault
ansible-vault view secrets.yml --ask-vault-pass

# Editar vault
ansible-vault edit secrets.yml --ask-vault-pass

# Cambiar contraseña del vault
ansible-vault rekey secrets.yml --ask-vault-pass

# Encriptar archivo existente
ansible-vault encrypt secrets.yml --ask-vault-pass

# Desencriptar archivo
ansible-vault decrypt secrets.yml --ask-vault-pass
```

## 🔐 Seguridad

### ⚠️ IMPORTANTE: No commitear

- ❌ Nunca subas `secrets.yml` sin encriptar
- ❌ Nunca subas `.vault_pass` o archivos de contraseñas
- ❌ Nunca subas `inventory.ini` con IPs de producción reales
- ❌ Nunca subas claves SSH privadas

### ✅ Buenas prácticas

- ✅ Siempre usa `ansible-vault` para secretos
- ✅ Usa `.gitignore` apropiado
- ✅ Mantén `.vault_pass` local y seguro
- ✅ Usa variables de entorno en CI/CD
- ✅ Revisa cambios antes de hacer commit: `git diff`

## 🧪 Testing

### Verificar que el load balancer funciona
```bash
# Desde el load balancer
curl http://localhost

# Desde tu máquina
curl http://192.168.1.10
```

Deberías ver respuestas alternando entre los servidores web.

### Verificar logs de NGINX
```bash
# En el load balancer o web servers
ansible all -i inventory.ini -m shell -a "tail -f /var/log/nginx/access.log" -e @secrets.yml --vault-password-file .vault_pass
```

## 📚 Documentación Adicional

- [Documentación de Ansible](https://docs.ansible.com/)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html)
- [NGINX Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)