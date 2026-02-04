class SoccerAgent:
    def __init__(self):
        self.ball_position = "far"
        self.agent_position = "center"
        self.has_ball = False

    def sense_environment(self):
        print("📡 Sensing environment...")
        print(f"Ball is {self.ball_position}")
        print(f"Agent is at {self.agent_position}")

    def move_towards_ball(self):
        print("🚶 Moving toward the ball...")
        self.agent_position = "near"
        self.ball_position = "near"

    def take_possession(self):
        if self.agent_position == "near":
            print("⚽ Agent got the ball!")
            self.has_ball = True

    def shoot_goal(self):
        if self.has_ball:
            print("🥅 Shooting toward the goal...")
            print("🎉 Goal scored!")
        else:
            print("❌ Cannot shoot without the ball.")

# ---- Running the Agent ----
agent = SoccerAgent()
agent.sense_environment()
agent.move_towards_ball()
agent.take_possession()
agent.shoot_goal()
