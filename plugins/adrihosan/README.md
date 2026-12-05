# Adrihosan para Claude Code

Con este plugin, Claude consulta el catálogo de [adrihosan.com](https://www.adrihosan.com) mientras hablas con él: azulejos, suelos, porcelánico, platos de ducha, mamparas, grifería, sanitarios y muebles de baño, con su precio y el enlace a la ficha. También lee las guías del blog.

## Instalar

En Claude Code:

```
/plugin marketplace add IAparatodos/adrihosan-claude
/plugin install adrihosan@adrihosan
```

## Qué trae

- **Conexión al catálogo** (`https://mcp.adrihosan.com/mcp`). Es pública y de solo lectura, y no pide claves. Claude ve lo mismo que ves tú en la web: productos, categorías, blog y preguntas frecuentes. Nada de pedidos ni datos de clientes.
- **Skill `asesor-compra`**. Te ayuda a elegir entre modelos y te dice cuántas cajas necesitas para tus metros. Las dudas de envío o devolución las contesta con lo que dice la tienda.

## Ejemplos

- «Busco un plato de ducha de 120x80 antideslizante, ¿qué tiene Adrihosan?»
- «Tengo 14 m² de baño. ¿Cuántas cajas del Ziro Perla 60x120 necesito y cuánto sale?»
- «Quiero un suelo imitación madera para la cocina, que no resbale.»
- «¿Adrihosan sube el material a casa?»

## Precios

Los precios de adrihosan.com van **sin IVA**, y Claude los da siempre con «+ IVA». Los portes salen en el carrito según tu código postal.

## Contacto

Para comprar o para cualquier cosa de un pedido, habla con la tienda: [adrihosan.com/contacto](https://www.adrihosan.com/contacto/) · comercial@adrihosan.com · +34 96 195 71 36 · WhatsApp +34 647 145 730.

## Licencia

MIT. El nombre y el logo de Adrihosan son marca registrada y no entran en la licencia. Ver [LICENSE](LICENSE).
