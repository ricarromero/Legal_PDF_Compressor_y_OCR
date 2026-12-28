# DocLex PDF: compresor y OCR de documentos jurídicos

Aplicación web que reduce el peso de archivos PDF y reconoce el texto de documentos escaneados. **Los documentos se procesan en el navegador y no se suben a ningún servidor.**

La hice para un problema concreto: los portales judiciales suelen limitar el tamaño de los archivos y muchos escritos escaneados lo superan. Hoy la usa un estudio jurídico.

**[Ver la aplicación](https://doclex.vercel.app/)**

![Pantalla principal de DocLex PDF](public/captura-doclex.png)

## Qué hace

- **Compresión:** ajusta el PDF para intentar que pese menos de 450 KB y avisa si lo logró.
- **OCR en español e inglés:** genera un PDF en el que se puede buscar, seleccionar y copiar texto.
- **Exportación:** permite copiar el texto o descargarlo como `.txt` o `.doc`.

## Privacidad

- La lectura del PDF, la compresión y el OCR se ejecutan en la computadora del usuario.
- La aplicación no tiene backend ni guarda los documentos.
- Se necesita conexión para descargar la aplicación, las tipografías, el componente que lee PDF y los archivos del OCR. Esas descargas no incluyen el contenido del documento.

## Cómo funciona la compresión

1. Reparte un presupuesto total de 390 KB entre las páginas, para dejar margen hasta los 450 KB.
2. Convierte cada página en una imagen JPEG.
3. Baja la calidad de a poco hasta entrar en el presupuesto. Si no alcanza, también reduce la escala.
4. Arma un PDF nuevo con esas imágenes.

### Limitaciones

- El PDF comprimido queda formado por imágenes, así que pierde el texto seleccionable del original.
- Los documentos con muchas páginas pueden superar los 450 KB o perder nitidez.
- No procesa archivos protegidos con contraseña.
- El resultado del OCR depende de la calidad del escaneo y conviene revisarlo.

## Tecnologías

React 19, Vite, PDF.js, jsPDF, Tesseract.js, Lucide React y CSS.

## Instalación

Requiere una versión de Node.js compatible con Vite 8.

```bash
git clone https://github.com/ricarromero/Legal_PDF_Compressor_y_OCR.git
cd Legal_PDF_Compressor_y_OCR
npm install
npm run dev
```

Para generar la versión de producción: `npm run build`.

## Licencia

MIT.

## Autor

Ricardo Romero · [GitHub](https://github.com/ricarromero) · [LinkedIn](https://linkedin.com/in/ricardo-octavio-romero-896860263)
