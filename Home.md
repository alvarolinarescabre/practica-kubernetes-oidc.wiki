# ¡Bienvenidos a la Práctica de Kubernetes OIDC!

### Descripción General de la Práctica

1.  **Instalar Krew y el Plugin OIDC:** Preparar `kubectl`.
2.  **Iniciar Minikube y Habilitar Ingress:** Iniciar Minikube, configurar OIDC en el API server y habilitar el controlador de Ingress NGINX.
3.  **Configurar DNS Local (Archivo `hosts`):** Hacer que `dex.minikube.local` apunte a la IP de Minikube.
4.  **Instalar Dex (Proveedor OIDC):** Desplegar Dex con un `Service` de tipo `ClusterIP` y un `Ingress`.
5.  **Configurar RBAC:** Crear los permisos para `alice`.
6.  **Configurar `kubectl` (Cliente):** Conectar `kubectl` a la URL del Ingress (`dex.minikube.local`).
7.  **Verificación:** Probar el login y los permisos.

-----

### Paso 1: Instalar Krew y el plugin `oidc-login`

(Este paso es idéntico al anterior. Si ya lo hiciste, puedes saltarlo).

**1. Instalar Krew (para Linux/macOS):**

```bash
(
  set -x; cd "$(mktemp -d)" &&
  OS="$(uname | tr '[:upper:]' '[:lower:]')" &&
  ARCH="$(uname -m | sed -e 's/x86_64/amd64/' -e 's/\(arm\)\(64\)\?.*/\1\2/' -e 's/aarch64$/arm64/')" &&
  KREW="krew-${OS}_${ARCH}" &&
  curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/${KREW}.tar.gz" &&
  tar zxvf "${KREW}.tar.gz" &&
  ./"${KREW}" install krew
)
```

**2. Configurar tu $PATH:**
Añade esta línea a tu `~/.bashrc` o `~/.zshrc` y reinicia tu terminal o ejecuta `source ~/.bashrc`.

```bash
export PATH="${KPATH:=$HOME/.krew/bin:$PATH}"
```

**3. Instalar el plugin `oidc-login`:**

```bash
kubectl krew install oidc-login
```

-----

### Paso 2: Iniciar Minikube y Habilitar Ingress

Aquí está el primer cambio clave. El API server de K8s (`--oidc-issuer-url`) debe apuntar a la **URL del Ingress** que crearemos.

```bash
# Define el hostname que usaremos
export DEX_DOMAIN="dex.minikube.local"

# Detén minikube si está corriendo
minikube delete

# Inicia minikube con los flags de OIDC apuntando al futuro Ingress
minikube start \
    --extra-config=apiserver.oidc-issuer-url=http://$DEX_DOMAIN \
    --extra-config=apiserver.oidc-client-id=kubernetes \
    --extra-config=apiserver.oidc-username-claim=email \
    --extra-config=apiserver.oidc-username-prefix="oidc:" \
    --extra-config=apiserver.oidc-groups-claim=groups

# Habilita el addon de Ingress NGINX
minikube addons enable ingress
```

-----

### Paso 3: Configurar DNS Local (Archivo `hosts`)

Tu máquina local (y el API server de K8s que corre en Minikube) deben saber qué IP corresponde a `dex.minikube.local`. Lo haremos apuntando a la IP de Minikube.

**1. Obtén la IP de Minikube:**

```bash
minikube ip
```

**2. Edita tu archivo `hosts`:**
Necesitarás permisos de administrador (usa `sudo`).

  * **macOS/Linux:** `sudo nano /etc/hosts`
  * **Windows:** `C:\Windows\System32\drivers\etc\hosts`

Añade la siguiente línea al final del archivo, reemplazando `(IP_DE_MINIKUBE)` por la IP que obtuviste en el paso anterior:

```text
(IP_DE_MINIKUBE)   dex.minikube.local
```

**Ejemplo:**

```text
192.168.49.2   dex.minikube.local
```

-----

### Paso 4: Instalar Dex (con Ingress)

Ahora, desplegaremos Dex. Fíjate en los cambios:

  * El `issuer` en el `ConfigMap` también es `http://dex.minikube.local`.
  * El `Service` es de tipo `ClusterIP` (interno), no `NodePort`.
  * Añadimos un recurso `Ingress` para exponer el servicio en `dex.minikube.local`.

Crea un archivo `dex-ingress.yaml`:

```yaml
# dex-ingress.yaml

apiVersion: v1
kind: Namespace
metadata:
  name: auth
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: dex-config
  namespace: auth
data:
  config.yaml: |
    # El issuer DEBE ser la URL externa (Ingress)
    issuer: http://dex.minikube.local
    storage:
      type: memory
    web:
      http: 0.0.0.0:5556

    staticClients:
    - id: kubernetes
      name: Kubernetes
      secret: "super-secreto"
      redirectURIs:
      - 'http://127.0.0.1:8000/callback' 

    staticPasswords:
    - email: "alice@example.com"
      hash: "$2a$10$2b2riC1e1M4T1S.c.Y5I9u.w.Gj0a02n.NTVT.0..t69oM/gaqym"
      username: "alice"

    enablePasswordDB: true
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dex
  namespace: auth
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dex
  template:
    metadata:
      labels:
        app: dex
    spec:
      containers:
      - name: dex
        image: ghcr.io/dexidp/dex:v2.38.0
        command: ["/usr/local/bin/dex", "serve", "/etc/dex/config.yaml"]
        ports:
        - containerPort: 5556
        volumeMounts:
        - name: config
          mountPath: /etc/dex
      volumes:
      - name: config
        configMap:
          name: dex-config
          items:
          - key: config.yaml
            path: config.yaml
---
apiVersion: v1
kind: Service
metadata:
  name: dex
  namespace: auth
spec:
  # Ahora es ClusterIP, solo accesible dentro del clúster
  type: ClusterIP 
  selector:
    app: dex
  ports:
  - name: http
    port: 5556
    targetPort: 5556
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dex-ingress
  namespace: auth
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: "dex.minikube.local"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: dex
            port:
              number: 5556
```

**Aplica el manifiesto:**

```bash
kubectl apply -f dex-ingress.yaml
```

**Verificación (Opcional pero recomendado):**
Espera unos 30 segundos a que el Ingress se configure y prueba:

```bash
curl http://dex.minikube.local/
```

Deberías ver una respuesta HTML de Dex (ej. "Dex"). Si obtienes un 404 de NGINX, espera un poco más. Si no se resuelve, revisa tu archivo `hosts`.

-----

### Paso 5: Configurar RBAC (Los Permisos)

Este paso es idéntico. Le damos a `oidc:alice@example.com` permisos de `pod-reader`.

**1. Crear el `Role` (`pod-reader-role.yaml`):**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f pod-reader-role.yaml
```

**2. Crear el `RoleBinding` (`alice-binding.yaml`):**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: alice-can-read-pods
  namespace: default
subjects:
- kind: User
  name: "oidc:alice@example.com" 
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f alice-binding.yaml
```

-----

### Paso 6: Configurar `kubectl` (El Cliente OIDC)

Configuramos `kubectl` para usar el plugin `oidc-login` y apuntarlo a nuestra URL de Ingress.

```bash
# La URL externa de Dex es ahora nuestro dominio
export DEX_EXTERNAL_URL="http://dex.minikube.local"

# Configura el usuario 'alice' en kubeconfig
kubectl config set-credentials alice \
    --exec-api-version=client.authentication.k8s.io/v1beta1 \
    --exec-command=kubectl \
    --exec-arg=oidc-login \
    --exec-arg=get-token \
    --exec-arg=--oidc-issuer-url=$DEX_EXTERNAL_URL \
    --exec-arg=--oidc-client-id=kubernetes \
    --exec-arg=--oidc-client-secret=super-secreto

# Configura el contexto 'alice-context'
kubectl config set-context alice-context --cluster=minikube --user=alice
```

-----

### Paso 7: Verificación (La Solución)

**1. Cambia al contexto de Alice:**

```bash
kubectl config use-context alice-context
```

**2. Ejecuta el comando (Verificación de Éxito):**

```bash
kubectl get pods
```

  * **Qué sucede:** `oidc-login` se activa. Se abre tu navegador en `http://dex.minikube.local`.
  * Inicia sesión con:
      * Usuario: `alice@example.com`
      * Contraseña: `password`
  * Dex te autentica y `oidc-login` obtiene el token.
  * **Resultado:** Verás la lista de pods. **¡Éxito\!**

**3. Prueba un comando no permitido (Verificación de Falla):**

```bash
kubectl get nodes
```

  * **Resultado:** `Error from server (Forbidden): nodes is forbidden: User "oidc:alice@example.com" cannot list resource "nodes" in API group "" at the cluster scope`

-----

### Limpieza

1.  **Vuelve a ser admin:**
    ```bash
    kubectl config use-context minikube
    ```
2.  **Limpia tu archivo `hosts`:**
    No olvides eliminar la línea `(IP_DE_MINIKUBE) dex.minikube.local` de tu archivo `/etc/hosts`.
3.  **Borra el clúster:**
    ```bash
    minikube delete
    ```