# Cómo dejar en línea profesormunita.cl

## 1. Crear el repositorio en GitHub
1. Entra a github.com con tu cuenta y pulsa **New repository**.
2. Nombre: `renzomunita`. Elige **Public**. Pulsa **Create repository**.

## 2. Subir los archivos
1. Descomprime `sitio-renzo-final.zip` en tu computador.
2. En el repositorio, pulsa **Add file > Upload files**.
3. Arrastra TODO el contenido de la carpeta (index.html, CNAME, .nojekyll y la carpeta img). Ojo: los archivos sueltos, no la carpeta que los contiene.
   - Si Windows oculta `.nojekyll`, no importa mucho: el sitio funciona igual.
4. Pulsa **Commit changes**.

## 3. Activar GitHub Pages
1. En el repositorio: **Settings > Pages**.
2. En "Source" elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**. Guardar.
3. En "Custom domain" debe aparecer `profesormunita.cl` (lo toma del archivo CNAME). Si no, escríbelo y guarda.
4. En un par de minutos el sitio queda en https://TU-USUARIO.github.io/renzomunita/

## 4. Comprar el dominio en nic.cl
1. Entra a https://www.nic.cl y busca `profesormunita.cl`.
2. Si está libre, inscríbelo. Idealmente a nombre de Renzo (necesita su RUT; eso queda solo en NIC Chile, no en el sitio).
3. Paga con tarjeta o transferencia (revisa el precio vigente en la página de NIC).

## 5. Configurar los DNS (con Cloudflare, gratis)
NIC Chile pide "servidores de nombre" (DNS); no guarda los registros por ti. La forma más simple y gratuita es Cloudflare.
1. Crea una cuenta en https://dash.cloudflare.com y elige **Add a domain** > `profesormunita.cl` > plan **Free**.
2. Cloudflare te dará 2 servidores de nombre (algo como `xxx.ns.cloudflare.com`).
3. En nic.cl, en la administración del dominio, reemplaza los servidores de nombre por esos 2.
4. En Cloudflare, sección **DNS > Records**, crea estos registros (todos con la nube en GRIS, "DNS only"):

| Tipo  | Nombre | Valor                      |
|-------|--------|----------------------------|
| A     | @      | 185.199.108.153            |
| A     | @      | 185.199.109.153            |
| A     | @      | 185.199.110.153            |
| A     | @      | 185.199.111.153            |
| CNAME | www    | TU-USUARIO.github.io       |

## 6. Activar el candado (HTTPS)
1. Espera entre 1 y 24 horas a que los DNS se propaguen.
2. Vuelve a GitHub: **Settings > Pages**, debe decir que el dominio está bien configurado.
3. Marca **Enforce HTTPS**.
4. Listo: https://profesormunita.cl

## Para actualizar el sitio después
Edita `index.html` en GitHub (ícono del lápiz) o sube el archivo nuevo con **Upload files**. Los cambios aparecen en 1 o 2 minutos.
