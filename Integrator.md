Integrators are used to calculate the position of an object in the next frame. 
Aplied force, mass, previous velocity and position is sent to the integrator as input and new position should be written in place of the current position. 
Integrators are compute shaders.

# Adding New Integrator
To add a new integrator there is few steps should be taken.
- Write compute shader
- Add it to the integrators
- Use it

## Write Compute Shader
New integrator has to be written as a compute shader. If it is using a different format than the regular integration parameters, eg. verlet integrator uses different parameters than current velocity, positin and force. You have to prepare the parameters for your own integrator. For this purpose,
FIRST_RUN and LAST_RUN macros should be used as in the example.
```
#ifdef FIRST_RUN
    currentVelocity += currentAcceleration * timeStep / 2;
#elif defined(LAST_RUN)
    position[id] += currentVelocity * timeStep;
    currentVelocity += currentAcceleration * timeStep/ 2;
#else
    position[id] += currentVelocity * timeStep;
    currentVelocity += currentAcceleration * timeStep ;
#endif
```

## Add it to the Integrators
In Integrator.h file there is a public property which holds the integrator names as an enum type. New integrator has to be added in this enum and it has to be before INTEGRATOR_SIZE variable. 
Secondly, your compute shaders relative path has to be registered via integratorShaderSources property in Integrator class. the order of the paths in integratorShaderSources has to be the same with the enum names.

## Use Newly added integrator
```
physics_engine::PhysicsEngine::getInstance().setIntegrator(physics_engine::Integrator::LEAP_FROG, 0.001);
```
line has to be called. second parameter is the time step to prepare the parameters for newly set integrator.