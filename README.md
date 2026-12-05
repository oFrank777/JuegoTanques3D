<div align="center">

<img src=".github/assets/banner.svg" alt="JuegoTanques3D — combate de tanques 3D en Unity" width="100%">

![Unity](https://img.shields.io/badge/Unity-2022.3_LTS-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-gameplay-512BD4?logo=csharp&logoColor=white)
![Status](https://img.shields.io/badge/status-prototipo_jugable-2ea44f)

</div>

Juego de combate de tanques en 3D hecho en **Unity 2022.3 LTS**. El jugador conduce un tanque, apunta la torreta y dispara proyectiles con física real contra tanques enemigos controlados por una máquina de estados. Un panel en pantalla permite cambiar en vivo la fuerza, la gravedad, la masa y el arrastre del proyectil, así que el juego también sirve para experimentar con balística.

## Qué incluye

| Sistema | Script | Detalle |
|---|---|---|
| Control del tanque | `ControladorTanque.cs` | Movimiento con `Rigidbody` y rotación de la torreta |
| Disparo | `SistemaDisparo.cs`, `Proyectil.cs` | Proyectiles físicos; dispara con `Espacio` o clic izquierdo |
| IA enemiga | `EnemigoIA.cs` | Máquina de estados: patrulla → persecución → ataque → flanqueo |
| Física en vivo | `PanelFisicaUI.cs` | Sliders de fuerza, gravedad, masa y *drag* (tecla `F`) |
| Vida y puntaje | `SistemaVida.cs`, `SistemaPuntaje.cs` | Daño, destrucción y marcador |
| Partida | `GestorJuego.cs`, `InterfazUsuario.cs` | Flujo de juego y HUD |
| Cámara | `CamaraSeguimiento.cs` | Cámara en tercera persona que sigue al tanque |
| Escena procedural | `ConfiguradorEscena.cs` | Construye toda la escena desde código al presionar Play |

## Cómo ejecutarlo

1. Abre la carpeta con **Unity Hub** usando el editor **2022.3.62f3** (o cualquier 2022.3 LTS).
2. Abre `Assets/Scenes/SampleScene.unity`.
3. Presiona ▶ **Play**. `ConfiguradorEscena` genera el terreno, los tanques y la interfaz.

> Para dejar la escena guardada en disco, haz clic derecho sobre el componente `ConfiguradorEscena` y elige **Generar Escena Permanente**.

## Controles

| Acción | Tecla |
|---|---|
| Avanzar / girar | `W` `A` `S` `D` o flechas |
| Girar torreta | `Q` / `E` |
| Disparar | `Espacio` / clic izquierdo |
| Panel de física | `F` |

## Estructura

```
Assets/
├── Scenes/SampleScene.unity
└── Scripts/            # 11 scripts de gameplay, IA, física e interfaz
Packages/               # dependencias de Unity
ProjectSettings/        # configuración del proyecto
```

---

<sub>Ower Frank Lopez Arela · [LinkedIn](https://www.linkedin.com/in/owerfrank-data/) · [GitHub](https://github.com/OwerLopez)</sub>
