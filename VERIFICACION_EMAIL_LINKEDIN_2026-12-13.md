# Verificación email + LinkedIn — paginas_amarillas_aytopolpole (v1.1.0, 2026-12-13)

Actualización masiva de la serie `paginas_amarillas_*`: búsqueda por correo y LinkedIn, verificación de correos e importación desde `sc_env_can (open)/enviados.json`.

- LinkedIn corporativo asignado: `https://www.linkedin.com/company/ayuntamiento-de-siero`
- Filas con LinkedIn tras la actualización: 93
- Correos con MX correcto en esta pasada: 1
- Correos importados desde enviados.json: 0

## Corréos con sintaxis válida pero SIN registro MX (revisar)

- `aisotos@aytopol.org`
- `alcaldia@aytopol.org`
- `aretolaza@aytopol.org`
- `asanchezs@aytopol.org`
- `asistenciavictima@aytopol.org`
- `bfernandezs@aytopol.org`
- `bvirto@aytopol.org`
- `c.asociaciones@aytopol.org`
- `casamujer@aytopol.org`
- `ccapdevila@aytopol.org`
- `cecervantes@aytopol.org`
- `centrodearte@aytopol.org`
- `centrodeformacion@aytopol.org`
- `cggaitan@aytopol.org`
- `cmartinezc@aytopol.org`
- `compras@aytopol.org`
- `comunicacion@aytopol.org`
- `concejaliaeconomia@aytopol.org`
- `concejaliaeducacion@aytopol.org`
- `consultasconsumo@aytopol.org`
- `contratacion@aytopol.org`
- `cooperacion@aytopol.org`
- `crodrigom@aytopol.org`
- `cultura@aytopol.org`
- `cvillalon@aytopol.org`
- `departamentodeurbanismo@aytopol.org`
- `deportes@aytopol.org`
- `desarrolloeconomico@aytopol.org`
- `distritocentro@aytopol.org`
- `earranz@aytopol.org`
- `educacion@aytopol.org`
- `emusicaydanza@aytopol.org`
- `fcasanova@aytopol.org`
- `fmartinez@aytopol.org`
- `fmontenegro@aytopol.org`
- `infancia@aytopol.org`
- `info@aytopol.org`
- `informatica@aytopol.org`
- `innovaciontecnologica@aytopol.org`
- `japolo@aytopol.org`
- `jefaturapolicia@aytopol.org`
- `jmontero@aytopol.org`
- `jrodriguezb@aytopol.org`
- `juventud@aytopol.org`
- `ludoteca.pjc@aytopol.org`
- `m.ambiente@aytopol.org`
- `mayores@aytopol.org`
- `mcarcas@aytopol.org`
- `mespin@aytopol.org`
- `mgarciaa@aytopol.org`
- `mguadalfajara@aytopol.org`
- `mjortiz@aytopol.org`
- `mmartin@aytopol.org`
- `mmorales@aytopol.org`
- `movilidadytransportes@aytopol.org`
- `mrodriguez@aytopol.org`
- `oculebradas@aytopol.org`
- `oij@imagina.aytopol.org`
- `padron@aytopol.org`
- `participacion@aytopol.org`
- `piv@aytopol.org`
- `proteccioncivil@aytopol.org`
- `psico@aytopol.org`
- `puntopae@aytopol.org`
- `rentas@aytopol.org`
- `rgarciaa@aytopol.org`
- `sac@aytopol.org`
- `salud@aytopol.org`
- `seguridadciudadana@aytopol.org`
- `tesoreria@aytopol.org`
- `trafico@aytopol.org`
- `uac.sciudadana@aytopol.org`
- `urbanismoylicencias@aytopol.org`

## Correos con sintaxis inválida (revisar)

- `+34 91 659 76 00`
- `+34 924 00 00 00`
- `28100`
- `Pola de Siero`
- `https://www.aytopol.org/es/ayuntamiento/gobierno-y-administracion/concejalias`

## Ficheros de datos

- CSV `data/contacts.csv`: 81 filas, 67 con LinkedIn
- CSV `data/people.csv`: 27 filas, 26 con LinkedIn

## Avisos

- CRITICO: plantilla clonada de Alcobendas; persona de referencia y dominio @aytopol.org inventados. Rehacer con datos reales de Pola de Siero/Siero.

## Idiomas de documentación

- es: `README.md`
- en: `docs/README.en.md`
- eu: `docs/README.eu.md`
- ast: `docs/README.ast.md`

## Búsqueda por correo / LinkedIn

```bash
python3 buscar_contactos.py --email texto
python3 buscar_contactos.py --linkedin empresa
python3 buscar_contactos.py --con-email
python3 buscar_contactos.py --con-linkedin
```


Nota: `email_verificacion` = `ok_mx` (sintaxis + MX), `sintaxis_ok_sin_mx`, `sintaxis_invalida` o `sin_correo_publicado`. La titularidad de los correos importados desde enviados.json se infiere del localpart/dominio y debe confirmarse en la fuente oficial. No se han añadido perfiles personales de LinkedIn sin verificación concluyente.
