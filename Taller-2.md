**Nota:** El taller 2 lo hice con el proyecto que estamos realizando, del grupo estudIAntes, y subí las modificaciones a la rama development.
***
# Funciones del producto trabajadas:
1. Ingreso de horarios de clase y tiempos no disponibles.
2. Ingreso de bloques de estudio disponibles.
3. Visualizar la rutina actual.
4. Diseño responsivo para dispositivos móviles y de escritorio.
***
# Estructura del proyecto:
<img width="206" height="851" alt="image" src="https://github.com/user-attachments/assets/cce93048-3a71-49c3-a8ed-50bd2718d363" />

***

# Capturas de pantalla:
### 1. Página inicial de bienvenida:
<img width="1918" height="908" alt="image" src="https://github.com/user-attachments/assets/de1b4f69-89aa-4a75-a9b9-b25223665f76" />

### 2. Página de horarios: 
Acá se puede agregar los horarios ocupados y el motivo de su ocupación, los bloques de tiempo disponibles para estudiar, y visualizar estos tiempos (ocupados y disponibles)
<img width="1918" height="767" alt="image" src="https://github.com/user-attachments/assets/5a8942e7-0d0b-45cb-b030-066cbd75627a" />
<img width="1877" height="898" alt="image" src="https://github.com/user-attachments/assets/9a72867f-f85f-41d5-8348-1012649117de" />

Es reponsivo:

<img width="918" height="880" alt="image" src="https://github.com/user-attachments/assets/d5dea641-8f34-4d71-bf0d-9df6065223a0" />
<img width="913" height="877" alt="image" src="https://github.com/user-attachments/assets/7ed6cf30-5406-41b9-a542-0ea952e4f7ae" />

<img width="932" height="908" alt="image" src="https://github.com/user-attachments/assets/1e2722cf-1468-407f-98ab-adf4261d36d0" />
<img width="751" height="913" alt="image" src="https://github.com/user-attachments/assets/3654db86-7ec7-41f3-ab1a-67060a7d59a1" />


### 3. Ventanas modales:
Editar:
<img width="1751" height="891" alt="image" src="https://github.com/user-attachments/assets/39907ba9-82dc-4a9c-839d-fac568be6d29" />
<img width="917" height="837" alt="image" src="https://github.com/user-attachments/assets/3bd1374c-0ad2-48af-b8ba-bc51518fa2b8" />

Eliminar:
<img width="1742" height="883" alt="image" src="https://github.com/user-attachments/assets/45c9e1dd-8deb-4350-9a67-9680708b5446" />
<img width="887" height="838" alt="image" src="https://github.com/user-attachments/assets/52df7297-7d20-4fe5-b79d-2df5447143c9" />

### 4. Validaciones al entrar los horarios:
* Horas de inicio y fin realistas
<img width="752" height="563" alt="image" src="https://github.com/user-attachments/assets/55890b4e-491e-48e3-bf9c-8241fdd3d87d" />

* No cruzar horarios ocupados:
<img width="1877" height="670" alt="image" src="https://github.com/user-attachments/assets/69744f1f-9bac-4c3f-a130-f0e0b73cdcdc" />

* No cruzar un bloque disponible con uno ocupado:
<img width="682" height="777" alt="image" src="https://github.com/user-attachments/assets/05c673c1-da76-41d5-864b-c1e6324c0ba9" />

* No cruzar bloques disponibles, si hay 2 que tienen horas seguidas se juntan:
Ejemplo: Lunes 7am - 9am y Lunes 8am - 11am, el sistema pondra como definitivo Lunes 7am - 11am
<img width="1776" height="493" alt="image" src="https://github.com/user-attachments/assets/342d03ba-28ae-44ec-9309-b65a68b6b0e6" />
<img width="1662" height="442" alt="image" src="https://github.com/user-attachments/assets/0200b0d1-dc07-478c-b6c8-ba07493e8f56" />

* Al agregar un horario o editarlo y que este se cruce con algún bloque disponible, este bloque se borrará y se dará una notificación del porque:
<img width="747" height="832" alt="image" src="https://github.com/user-attachments/assets/35598ba8-8ab2-4fb9-a4a1-509a66c67bb5" />
<img width="517" height="131" alt="image" src="https://github.com/user-attachments/assets/826d1a6e-5aeb-4b84-bff5-ea5508ef5bb1" />

<img width="1892" height="912" alt="image" src="https://github.com/user-attachments/assets/f23dff61-95e3-48f5-89a4-bbb897737586" />
<img width="1721" height="778" alt="image" src="https://github.com/user-attachments/assets/4c2b73d4-000e-4ac1-9ba1-6c2aad5b8d51" />

### 5. Rutina gráfica:
<img width="1521" height="912" alt="Captura de pantalla 2025-08-25 215118" src="https://github.com/user-attachments/assets/2efe8d63-d4e4-4864-9e06-0b6d24933906" />
<img width="925" height="897" alt="image" src="https://github.com/user-attachments/assets/3d8f1eca-e008-4314-9aca-e7e85a607df3" />

Se puede mover y ver el cuadro completo en responsivo: <img width="1017" height="649" alt="image" src="https://github.com/user-attachments/assets/a921647a-29c3-4908-b5bd-e5573de8a4a1" />


