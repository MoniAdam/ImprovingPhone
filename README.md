# ImprovingPhone (Mobile Control)

Código fuente del control PCF **Mobile Control** de Ossama Saleh (`ossamaSaleh/OS.Mobile`), copiado a este repositorio para usarlo en los campos de teléfono de CodeLaunch.

## Qué hace
Reemplaza el campo de teléfono estándar por un solo input con selector de país y número local. Guarda el número en formato internacional E.164 (por ejemplo `+971501234567`).

## Dónde se usa
- Propiedad `phoneValue`, de tipo `SingleLine.Phone` (ver `MobileControl/ControlManifest.Input.xml`).
- Campos previstos en CodeLaunch:
  - `imp_applicatephone` (Founder Phone)
  - `imp_contactsorcofoundersphone1`
  - `imp_contactsorcofoundersphone2`

## Compilar
Requiere Node.js y Power Platform CLI.

```bash
npm install
npm run build
```

## Empaquetar la solución
```bash
pac solution init --publisher-name <publisher> --publisher-prefix <prefijo>
pac solution add-reference --path .
dotnet build
```

Luego importa la solución generada en make.powerapps.com (Solutions > Import).

## Pendiente
- Asignar el control a los tres campos en el formulario correspondiente (Verify y Team).
- Decidir si reemplaza o convive con la versión JavaScript de intl-tel-input que hoy está comentada en el paso Team.

## Licencia
MIT (ver `LICENSE`).
