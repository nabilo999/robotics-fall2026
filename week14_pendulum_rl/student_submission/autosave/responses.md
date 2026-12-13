# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### action_demo_takeaway

Without a zero-force action, the agent can never coast. It has to push the cart left or right at every step, even when the pole is upright. In my runs, adding the option to coast increased the balanced time from 48 to 52 steps.

### algorithm_policy_map_texture

The blockier map is the Q-table map because it groups pole angles and angular velocities into bins and learns a separate value for each action in each bin. That creates sharp changes at the bin edges. The DQN’s value map looks smoother because its neural network uses what it learns in one state to estimate values for nearby states.

### algorithm_table_size

**Choice:** It has 8 times as many rows

### background_design_parts

The agent observes the pole angle and can push the cart to the right to catch a pole that’s tipping right. In my +1 alive run, a fall ended the episode, so keeping the pole upright let the agent keep earning points. The pole stayed upright for 100% of that replay.

### ethical_observation_vs_reward

The agent can observe the animal, but it will only care if hitting it costs points or ends the run early. If it can hit the animal and keep earning the same points for balancing, there’s no reason for it to learn to steer away.

### evaluation_replay_curve_DQN_170

Late in training, my last 10 runs averaged about 71 steps. In the replay, the cart kept the pole up for 137 steps, almost twice as long.

### evaluation_replay_curve_Q-learning_120

Late in training, my last 10 runs averaged 10.4 steps. In the replay, the pole fell after 10 steps while the cart was still to the left of the animal. That was about the same as training.

### observation_demo_takeaway

My longest run used cart position, cart velocity, and pole angular velocity. It balanced for 180 of 300 steps, compared with 48 using all four observations and 10 using only pole angle and angular velocity. Adding pole angle made the Q-table grow from 216 to 1,296 possible rows. With the same training budget, the agent had fewer chances to learn which push worked best in each row.

### pendulum_state_variables

The pole angle tells me which way the pole leans. When it starts leaning right from upright, the angle is positive. The pole angular velocity tells me how fast that angle is changing. If the pole is leaning right, a positive angular velocity means it’s tipping farther right, zero means it’s momentarily still, and a negative value means it’s rotating back toward upright.

### policy_map_reading_DQN_170

In the region where pole angle is about −5° and the pole is tipping left at about 2 radians per second, the agent prefers a left push (−10). That spot is blue on my map.

### policy_map_reading_Q-learning_120

In the region where pole angle is about −5° and the pole is tipping left, the agent prefers a left push (−10). The map stays blue as the angle changes because the only thing my agent could observe was its distance from the animal.

### reward_abs_angle

A signed pole angle would reward one side and punish the other, but with absolute value, leaning the same amount to either side gets the same penalty. The penalty is smallest when the pole is upright.

### reward_demo_objective

The reward made balancing worthwhile for the first agent because it earned points for keeping the pole upright and lost points when it fell. Spinning was worthwhile for the second agent because it earned more points the faster the pole rotated in either direction.

## Mission explanations

### mission_1

**Reward:** I gave it one point for every step it kept the pole up. That made the goal simple the longer it balanced, the more points it got. It made it to 157 steps.

**Observation:** I picked pole angle and angular velocity so the agent could tell two things which way the pole was leaning and whether it was still tipping or starting to come back.

**Action:** I gave it two choices, push left (−10) or push right (+10). That let it move the cart under the pole to catch it when it leaned either way.

**Policy Map:** The push map showed which move the agent learned to use. When the pole leaned about 5° to the right and was barely moving, it picked a right push. The value map showed where it expected to earn more points, meaning it expected to keep the pole up longer.

### mission_2

**Reward:** I gave the agent a point for each step it kept the pole up and took points away when the cart moved too fast or drifted from the center. It balanced for 137 steps and stayed about 19% of the half-track away from center on average.

**Observation:** I picked cart position and velocity so the agent could tell where the cart was and which way it was moving. Pole angle and angular velocity told it which way the pole was leaning and how fast it was tipping.

**Action:** I kept the left push (−10) and right push (+10) so the cart could catch the pole on either side.

**Policy Map:** The preferred push showed me which way the agent would move the cart in each situation. The state value showed how much reward it expected to earn from there. In my setup, a high value meant the agent expected to keep balancing with less drifting or speeding up.

### mission_3

**Reward:** I gave the agent 1 point for every step it stayed up. It lost 8 points if it fell and 25 if it hit the animal. I wanted it to balance while giving it a reason to avoid the animal.

**Observation:** I picked distance to the animal so the agent could tell which side it was on and how close it was. I added pole angle and angular velocity so it could tell which way the pole was leaning and how fast it was tipping.

**Action:** I kept two choices: push left (−10) or push right (+10). That gave the cart a way to catch the pole in either direction and steer away from the animal.

**Policy Map:** The preferred push showed which move the agent learned to pick in each situation. The state value showed how many points it expected to earn from there. A higher value meant it expected a better outcome under my balance and contact rules.

## Final reflection

What stood out to me was how much the agent’s behavior changed depending on the combination of inputs I gave it. I figured giving it all four observations would help it balance longer, but sometimes taking one away actually helped. With fewer inputs, it had fewer situations to learn from scratch, so it could get more practice with each one in the same amount of training. That made me think more about which information actually helps the model make a decision. Sometimes keeping it simple gets you a better result.
