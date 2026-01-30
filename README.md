# Opponent AI Architecture – Racing Game

## Overview

My contribution focused on building an AI system capable of:
- Driving the same physics-based vehicle as the player
- Competing on dynamically generated tracks
- Adapting to incomplete or evolving track data
- Remaining readable, debuggable, and extensible

The AI was designed to operate independently from hard-coded track data, allowing development to progress in parallel with other core systems.

---

## Development Context

The initial plan was to guide AI vehicles using **splines generated alongside the procedural track system**, enabling clean racing lines and predictable movement.

Due to the procedural track implementation still being under active development, I opted for a **data-agnostic navigation approach**.  
This ensured that AI development was not blocked and could later be upgraded to spline-based navigation without redesigning the system.

---

## System Structure

### Vehicle Control Abstraction

AI cars reuse the same vehicle class and Chaos-based physics system as the player.  
The distinction between player and AI cars exists only at the **input layer**.

The vehicle exposes a simple interface for AI control:

```cpp
void AArcadeCar::SetAIInputs(float Throttle, float Steering, float Brake, bool bHandbrake)
{
    if (!bIsAIControlled) return;

    ThrottleInput  = FMath::Clamp(Throttle, -1.f, 1.f);
    SteerInput     = FMath::Clamp(Steering, -1.f, 1.f);
    BrakeInput     = FMath::Clamp(Brake, 0.f, 1.f);
    bIsHandbraking = bHandbrake;
}
```


### AI Brain Update Loop

All opponent logic is implemented inside a dedicated `AICarBrainComponent`, attached to AI-controlled cars.

The component runs every frame, evaluates the environment, and sends high-level driving intent to the vehicle.

```cpp
// AICarBrainComponent.cpp
void UAICarBrainComponent::TickComponent(
    float DeltaTime,
    ELevelTick TickType,
    FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(DeltaTime, TickType, ThisTickFunction);

    if (!CarOwner) return;

    UpdateNavigationLogic();
    UpdateSpeedControl();

    CarOwner->SetAIInputs(DesiredThrottle, DesiredSteering);
}
```

### Steering Direction Evaluation

Steering decisions are based on vector math rather than predefined paths.

```cpp
// Determine steering direction relative to the car
FVector DesiredDirection = (TargetLocation - CarLocation).GetSafeNormal();

float SteeringDot = FVector::DotProduct(
    CarOwner->GetActorRightVector(),
    DesiredDirection
);

DesiredSteering = FMath::Clamp(SteeringDot, -1.f, 1.f);
```
This approach allows the AI to smoothly steer toward targets while remaining compatible with procedural layouts.

### Speed-Aware Throttle Control

Throttle input is adjusted dynamically based on the current vehicle speed.

```cpp
float CurrentSpeed = CarOwner->GetSpeedKMH();

DesiredThrottle = FMath::GetMappedRangeValueClamped(
    FVector2D(0.f, TargetSpeed),
    FVector2D(1.f, 0.2f),
    CurrentSpeed
);
```
This prevents the AI from constantly applying full throttle and results in more natural driving behavior.

### Track-Independent Navigation Logic

Rather than following predefined splines, the AI evaluates its surroundings dynamically and reacts to environmental boundaries such as track-side cones.

```cpp
// Simple avoidance force from nearby track boundaries
FVector AvoidanceDirection = FVector::ZeroVector;

for (const FVector& BoundaryLocation : NearbyBoundaries)
{
    FVector ToBoundary = CarLocation - BoundaryLocation;
    float Distance = ToBoundary.Size();

    if (Distance < AvoidanceRadius)
    {
        float Strength = 1.f - (Distance / AvoidanceRadius);
        AvoidanceDirection += ToBoundary.GetSafeNormal() * Strength;
    }
}

// Blend avoidance with forward target direction
DesiredDirection = (DesiredDirection + AvoidanceDirection * AvoidanceWeight).GetSafeNormal();
```
This approach allows the AI to remain robust on procedurally generated tracks without relying on pre-authored racing lines.

### Debug Visualization

To support rapid iteration and reasoning about AI decisions, debug visualization is built directly into the AI system.

```cpp
// Forward sensing line
DrawDebugLine(
    GetWorld(),
    CarLocation,
    CarLocation + CarOwner->GetActorForwardVector() * DebugDistance,
    FColor::Blue,
    false,
    0.f,
    0,
    2.f
);

// Target position visualization
DrawDebugSphere(
    GetWorld(),
    TargetLocation,
    50.f,
    12,
    FColor::Green,
    false,
    0.f
);
```
These visual aids make it possible to inspect AI perception, steering targets, and avoidance behavior in real time.

## Conclusion

The opponent AI system was designed to function reliably within the constraints of procedural content and limited development time.

By prioritizing modularity, shared systems, and loose coupling, the AI could be developed in parallel with other core features while remaining flexible enough to support future upgrades.
