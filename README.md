# cirtesub_description

Paquete de descripcion ROS 2 (Humble) para el robot CIRTESUB.

## Contenido

- `urdf/cirtesub.urdf`: modelo del robot
- `meshes/cirtesubdae.dae`: malla del casco

## Build

```bash
colcon build --packages-select cirtesub_description
source install/setup.bash
```

## Uso

```bash
ros2 pkg prefix cirtesub_description
```

## Cámaras del modelo Alpha

`urdf/cirtesub_dual_alpha.urdf.xacro` conserva las cámaras inferior y frontal
locales y añade estos montajes del equipo navigator:

| Cámara | Padre, relativo a `robot_name` | XYZ (m) |
|---|---|---|
| `stereo_left_camera` | `base_link` | `0.20 -0.06 0.03` |
| `stereo_right_camera` | `base_link` | `0.20 0.06 0.03` |
| `wrist_left_camera` | `alpha_left/ee_base_link` | `0.05 0 -0.05` |
| `wrist_right_camera` | `alpha_right/ee_base_link` | `0.05 0 -0.05` |

Cada cámara tiene los enlaces `<robot_name>/<cámara>/camera` y
`<robot_name>/<cámara>/optical_frame`, unidos mediante joints fijos. Las estéreo
tienen RPY `(pi/2, 0, pi/2)` entre `camera` y `optical_frame`: Z óptico apunta
hacia delante (+X de `base_link`), X hacia la derecha (+Y) e Y hacia abajo (+Z).
Esta conversión corresponde a los ejes de CIRTESUB y a las cámaras frontales
de la escena lowpoly; no se copian directamente los RPY del sistema `Vehicle`
de Stonefish. Las muñecas conservan la orientación de su efector final.
La muñeca derecha existe
solo con `arms:=dual`; la variante `arms:=single` conserva la izquierda y el par
estéreo. Se añaden TF, sin masas, colisiones, drivers ni procesamiento de imagen.

La simulación de estas cámaras está en `cirtesub_stonefish`. Sus muñecas se
calibran con B–E a cero. Stonefish conserva los centros mecánicos del CAD y
corrige únicamente el sentido de giro de B en ambos brazos. Persisten pequeñas
diferencias cinemáticas respecto al URDF durante el movimiento; un montaje fijo
no hace coincidir ambas poses en todo el recorrido. Véase el README de ese paquete.

## Comparación con el paquete del navigator

Origen consultado, sin modificar el equipo remoto:

```text
192.168.1.20:/home/cirtesub-navigator/sura_ws_meta/src/cirtesub_description
urdf/cirtesub_dual_alpha.urdf.xacro
```

Antes de incorporar las cámaras se compararon 39 archivos locales con 36 remotos,
excluyendo `.git` y cachés: **26 iguales, 10 diferentes y 3 solo locales**.
Las mallas comunes son idénticas; el local añade `alphas_mount.dae`,
`cirtesub_v2.dae` y `colissions_payload.blend`.

| Área | Local anterior a esta incorporación | Remoto |
|---|---|---|
| Cámaras | Inferior y frontal | Inferior desplazada, dos estéreo y dos muñecas; TF nuevas sin prefijo |
| Entorno | `sim`, localización `sim` | `real`, localización `real`, cámaras de bringup apagadas |
| Alpha | Manager separado en `/cirtesub/alpha/controller` | Configuración bajo `/cirtesub/controller`, opción `alpha_ros2_control` |
| Hardware Alpha por defecto | Simulación, puertos vacíos, actualización de 30 Hz | `use_sim=false`, `/dev/ttyUSB0` y `/dev/ttyUSB1`, actualización de 100 Hz |
| DVL | DVL75 y sus broadcasters | DVL A50, interfaz y broadcasters diferentes |
| Otros sensores | TF y presión de simulación locales | Otras TF de IMU, presión y DVL; presión de referencia de 85640 Pa |
| Propulsores | Lookup T200 y canales/offsets locales | Lookup A50, otros canales e inversiones, filtro y rampa PWM |
| MoveIt | Grupos con base flotante; límites B–E | Sin grupos flotantes; añade límites de las pinzas A |

Los diez archivos con diferencias eran:

- `urdf/cirtesub_dual_alpha.urdf.xacro`
- `urdf/cirtesub.urdf.xacro`
- `config/bringup_description.yaml`
- `config/ros2_control_params.yaml`
- `config/ros2_control_params_single_alpha.yaml`
- `config/ros2_control_params_dual_alpha.yaml`
- `config/diagnostics/hardware_components_diagnostics.yaml`
- `launch/robot_description.launch.py`
- `moveit2/cirtesub_dual_alpha.srdf.xacro`
- `moveit2/joint_limits.yaml`

Esta incorporación copia las posiciones de las cuatro cámaras nuevas,
añadiendo el prefijo `robot_name` y orientando los frames ópticos estéreo hacia
delante. Se conservan los controladores, hardware,
sensores, propulsores, MoveIt y cámaras inferior/frontal del paquete local.
