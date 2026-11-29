# Registro de Ventas con Cajeros Autorizados · Solana Devnet

Proyecto del **Solana Engineering Track: Advanced** (WayLearn). Ruta: proyecto guiado con una mejora funcional propia.

- **Participante:** Ariana López Campuzano
- **Program ID (Devnet):** `BNytJgPhua4QSg67HWgHSD3u5m2KPbxXPfkcChh6rW5q`
- **Repositorio:** https://github.com/ariana11lopezcam-cell/Registro-Ventas-Solana-App

## Qué hace

Registro de un negocio, sus clientes y sus ventas. Cada entidad vive en su propia cuenta (PDA):

| Cuenta | Semillas | Contenido |
| --- | --- | --- |
| Registro | `"registro"`, nombre, autoridad | autoridad, nombre, clientes (máx. 10), contador |
| Cliente | `"cliente"`, registro, id (u16) | id, nombre, compras, historial (máx. 10) |
| Venta | `"venta"`, cliente, SKU | SKU, descripción, monto |
| **Cajero** (mejora) | `"cajero"`, registro, wallet del cajero | registro, cajero, límite, ventas registradas |

## Mejora propia: cajeros autorizados con límite

En el programa base solo la autoridad puede registrar ventas, así que un negocio con empleados tendría que compartir su wallet. Ahora la autoridad delega **un solo permiso**, sin compartir claves.

| Instrucción | Firma | Regla |
| --- | --- | --- |
| `autorizar_cajero` | Autoridad | Crea el permiso. Límite > 0 y wallet distinta de la autoridad. |
| `cambiar_limite` | Autoridad | Actualiza el importe máximo por venta. |
| `revocar_cajero` | Autoridad | Cierra el permiso y recupera su renta. |
| `registrar_venta_cajero` | Cajero | Requiere permiso activo, `0 < monto <= límite` e historial con espacio. |

El cajero **no** puede crear clientes, corregir importes, devolver ventas ni administrar permisos.

**Alcance:** el límite es por venta, no diario (varias ventas pueden sumar más). El cajero paga la renta de cada cuenta Venta y, si la autoridad la devuelve, esa renta llega a la autoridad. El contador se reinicia si se revoca y se vuelve a autorizar.

Errores nuevos: `LimiteInvalido` (6002), `CajeroEsOwner` (6003), `MontoInvalido` (6004), `LimiteExcedido` (6005), `HistorialLleno` (6006).

## Estructura

| Ruta | Contenido |
| --- | --- |
| `programa/src/lib.rs` | Programa Rust + Anchor (base + mejora) |
| `pruebas-programa/` | Prueba de integración del programa (local, sin Devnet) |
| `src/solana/cajeros.ts`, `src/components/Cajeros.tsx` | Frontend de la mejora |
| `src/solana/` | PDAs, lecturas, acciones y envío de transacciones |
| `idl.json`, `clients/js/` | IDL y cliente generado con Codama |
| `tests/` | Pruebas del cliente |
| `docs/` | Guía paso a paso y entrega |

## Ejecutar

1. Despliega `programa/src/lib.rs` desde Solana Playground y exporta el IDL.
2. `npm ci`
3. `npm run configurar:idl -- ./tmp-idl/registro.json --program-id BNytJgPhua4QSg67HWgHSD3u5m2KPbxXPfkcChh6rW5q`
4. `npm run dev`

Detalle en [docs/GUIA-PASO-A-PASO.md](./docs/GUIA-PASO-A-PASO.md). El `idl.json` incluido corresponde al programa desplegado en Devnet.

## Pruebas

```bash
npm run verificar                 # TypeScript, pruebas del cliente y build
bash pruebas-programa/probar.sh   # programa en Rust (requiere Rust; tarda la primera vez)
```

## Evidencias en Devnet

- **Negocio de prueba:** Cafe Ana
- **Wallet autoridad:** `5Zbt35FVpCuTmwBkJPegDpMWmuiu825CGrTAQUufMXGW`
- **Wallet cajero:** `HHkffX8VeirXwyXCpSDD1iG6SQ76VLD8V2UXTdkLahAh`

| # | Operación | Firma | Resultado | Evidencia |
| --- | --- | --- | --- | --- |
| 1 | Crear registro | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/3K9Tdzitfp8xLRWQsDdrSCgoTNaNyDzXCWApMSiKoRNfaXnGCZKFoFrCH5urSeqz4WJJEeHMNAKRdG8gkjYCrF6v?cluster=devnet) |
| 2 | Crear cliente Ana | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/34xHsuneAfxZPck4krpZJcbWhMgv3SV2h26XuhYTgpv3F3kGGFHVuHsA8gq77qGmFdXHJgKTANZLZKRzyNbnFRKU?cluster=devnet) |
| 3 | Registrar venta CAF01 por 50 | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/4jXUDrtSViScT7gLvcBxSLQ4QT2JHDcxjcgtTXP6av9WZWj4aiu7vJdhENeuZ6b1pMuds1ZNSHMsXt8uMrsoefxH?cluster=devnet) |
| 4 | Corregir importe a 55 | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/D2NkoRMcv32SE6x1bTwXNFgqZCL2Y1uytZ8SgM7y699HKgSow6p9aKdxYHTLQqehkoT77Dr81UfweRronVcWnhs?cluster=devnet) |
| 5 | Devolución de CAF01 | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/3H4pk63y6NMxhqRtFyaqjFhNwmY6cSe4UTYJ3x26dsJynJgRyTYXdn18QU63888pkqa7rojRZ5HzTAZoE3CRKRg?cluster=devnet) |
| 6 | Autorizar cajero (límite 100) | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/2oXgbG9t1xZok6LzDvRc4beBVoMteQ1JdtHQpnCfhoWjixJawoT38G6UmZBUMgrizwiyz1kiiXo7M9TuSDj6e67g?cluster=devnet) |
| 7 | Venta por cajero CAF02 por 60 | Cajero | Confirmada | [Ver transacción](https://explorer.solana.com/tx/34hZ7L3efGS8JSeQVS9KSkpUnzbcRwSTuyfCoSkLTizJhSaBHny6XCPE3b1AL13hDJscguTfKGVCF5gUaxzZyTtx?cluster=devnet) |
| 8 | Venta CAF03 por 150 con límite 100 | Cajero | Rechazada en la app, sin firma | [Captura](./docs/evidencias/8-rechazo-limite.png) |
| 9 | Cambiar límite a 200 | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/5xwQAjWTgwyWKPtGan7YWBq77uqqjTbDKYEWxpj8jyna4djKNZspeFXkyD827tD8BQgLNm63ojyosnNTpDHdrKYQ?cluster=devnet) |
| 10 | Venta CAF03 por 150 con límite 200 | Cajero | Confirmada | [Ver transacción](https://explorer.solana.com/tx/3gy3JzpwGFya6uR1r8dhksqutHMuFN2bnfPTUPhNQD8WMAdrtKLZ6Pk1A3NkaLPsoPJvTradfgofF9VDqUi3QrJx?cluster=devnet) |
| 11 | Revocar cajero | Autoridad | Confirmada | [Ver transacción](https://explorer.solana.com/tx/51R87Eo9DBM8fmh8jjxZBsHQKWDv3Yk2iJxNanqBm2AGHxQQ99pe7pBBH6oyGkXagmirXRBR8kFGFajrbyvhsFxf?cluster=devnet) |
| 12 | Venta CAF04 tras la revocación | Cajero | Rechazada en la app, sin firma | [Captura](./docs/evidencias/12-rechazo-revocado.png) |

Los rechazos 8 y 12 los detecta primero la app. Las restricciones del programa se comprueban en la prueba local de `pruebas-programa/`.

## Créditos

Base: [Registro-Ventas-Solana-PDA](https://github.com/WayLearnLatam/Registro-Ventas-Solana-PDA) y [Registro-Ventas-Solana-App](https://github.com/WayLearnLatam/Registro-Ventas-Solana-App) de WayLearn. La mejora de cajeros se desarrolló con apoyo de IA (Claude).
