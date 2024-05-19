Este es el blog de la tercera práctica de la asignatura de Modelado y Simulación de Robots

# Table of Contents
1. [Graficas](#graficas)
2. [Theory](#theory)
3. [Difficulties](#difficulties)
4. [Conclusions](#conclusions)

# Graficas

En el siguiente apartado comentaré las gráficas que se han hecho para comparar el comportamiento del robot en los dos escenarios propuestos en la práctica.

## joint_state

Primero se pide una comparativa de las velocidades de las ruedas en los dos escenarios publicadas en joint_states.

La siguiente es la gráfica en floor:

![floor_joint_state1](https://github.com/ioana-pasca/modelado_p3/assets/92941087/6b44e012-108a-4617-9f25-7765d37eb576)

Y esta la de sand:

![sand_joint_state1](https://github.com/ioana-pasca/modelado_p3/assets/92941087/024635a4-4745-4b0f-8d6c-aff87916249b)


## joint_state y odom

Ahora se pide una comparativa de la velocidad de las ruedas publicadas en joint_states. Y los desplazamientos que el controlador cree hacer, publicados en el topic de la odometría. Comparativa que se debe realizar entre los dos escenarios.

La siguiente es la gráfica en floor:

![floor_joint_state_odom](https://github.com/ioana-pasca/modelado_p3/assets/92941087/e6585b7e-a67a-4c87-b3e1-582ca4be0594)

Y esta la de sand:

![sand_joint_state_odom](https://github.com/ioana-pasca/modelado_p3/assets/92941087/9b57e320-1f1f-4ff7-9989-642793c112b9)

## sensor_imu

Por último se pide una comparativa de las aceleraciones ejercidas por el robot en cada mundo, siendo de especial interés el momento en el cual choca con los cubos.

La siguiente es la gráfica en floor:

![floor_imu](https://github.com/ioana-pasca/modelado_p3/assets/92941087/efc362a0-c9f7-46d5-abbc-11c87a897e43)

Y esta la de sand:

![sand_imu](https://github.com/ioana-pasca/modelado_p3/assets/92941087/81083234-ec33-4dba-b8bb-25b7a2b016f6)
