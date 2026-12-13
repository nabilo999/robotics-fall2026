# Mission 3 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: animal_distance, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step + -25 x cart or pole hit animal + -8 x fell
- Steps balanced: 108
- Mean cart offset: 34.7% of half-track

## Explanations

### Reward

I gave the agent 1 point for every step it stayed up. It lost 8 points if it fell and 25 if it hit the animal. I wanted it to balance while giving it a reason to avoid the animal.

### Observation

I picked distance to the animal so the agent could tell which side it was on and how close it was. I added pole angle and angular velocity so it could tell which way the pole was leaning and how fast it was tipping.

### Action

I kept two choices: push left (−10) or push right (+10). That gave the cart a way to catch the pole in either direction and steer away from the animal.

### Policy_Map

The preferred push showed which move the agent learned to pick in each situation. The state value showed how many points it expected to earn from there. A higher value meant it expected a better outcome under my balance and contact rules.