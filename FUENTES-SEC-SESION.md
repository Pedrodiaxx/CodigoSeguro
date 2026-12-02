## SEC-02 y SEC-17 · La sesión · cerrado

Autor:      Esteban Priego

CWE:        CWE-302 Authentication Bypass by Assumed-Immutable Data · https://cwe.mitre.org/data/definitions/302.html
            Abstracción: Base. Su padre, CWE-1390 (Weak Authentication), es Class: demasiado general. (También es hijo de CWE-807, Base.)
            Por qué ese: el token era Base64 de id:username y el servidor lo creía inmutable; cambiando el id se entraba como otro usuario.

ASVS:       V7.2.1 (L1) · la verificación del token de sesión la hace un servicio de backend de confianza
            Cumple · server/src/auth.js:20-25 recalcula el HMAC-SHA256 y compara con timingSafeEqual
            Prueba: server/tests/regresion-sec02.test.js ("un token cambiado a mano no entra")

CVSS 3.1:   CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H = 9.8 (crítica)
            AV:N  se ataca por la web
            PR:N  no hace falta cuenta: se fabrica el token con cualquier id
            C:H · I:H · A:H  entra como admin: lee, modifica y borra todo

Arreglo:    commit 04b2d3d · server/tests/regresion-sec02.test.js
