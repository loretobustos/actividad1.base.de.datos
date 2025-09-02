# actividad1.base.de.datos

EJERCICIO 1
------------------------
1.
select rut_alumno as "rut", nombre_alumno as "nombre", direccion_alumno as "dirección", telefono_alumno as "teléfono" 
from datos_alumno 
where nombre_alumno like 'J%';

2.
select nombre_profesor as "Nombre Profesor", departamento as "Departamento" 
rom profesor 
where departamento='Idioma';

3.

select nombre_asignatura as "NAsignatura", jornada_asignatura as "Jornada" 
from datos_asignatura where 
creditos_asignatura>4;

4.
select nombre_profesoras "Profesor" 
from profesor 
order by departamento desc;

5.
select nombre_asignatura as "Asignatura", creditos_asignatura as "Créditos" 
from datos_asignatura 
order by creditos_asignatura desc, nombre_asignatura asc;


6.
select count(*) as "Cantidad Profesores Informática" 
from profesor 
where departamento='Informatica';

7.
select max(creditos_asignatura) as "Maximo de creditos"
from datos_asignatura;

8.
select trunc(avg(creditos_asignatura)) as "Promedio Créditos" 
from datos_asignatura;

9.
select count(*) as "Cantidad Asignaturas Diurnas" 
from datos_asignatura 
where jornada_asignatura='Diurna';


EJERCICIO 2
--------------------------------

1.
select nombre as "Proyecto", precio * 0.8 as "Precio con descuento" 
from proyecto;

2.
select nombre as "Empleado", (valor_hora*4*35)+30000 as "Sueldo Bruto" 
from empleado;


3.
select nombre as "Proyecto", trunc((fecha_termino-fecha_inicio)/30) as "Duración" 
from proyecto 
order by nombre desc;


4.
select nombre as "Empleado", (valor_hora*35*4)*0.19 as "Suma Descuentos Legales"
from empleado;

5.
select nombre as "Proyecto", (to_date('25/09/2024') - fecha_inicio) as "Dias Transcurrido"
from proyecto;

6.
select count(*) as "Cantidad Proyectos" 
from proyecto
where ((sysdate - fecha_inicio)/30)>6;


7.
select sum(precio) as "Suma Precio Proyectos" 
from proyecto;
