## Camion-Project
# A) Module camion.py

import numpy as np
import matplotlib.pyplot as plt
rng = np.random.default_rng()

### Force totale F & Torque
class Camion:
    def __init__(self, m, v0, theta0, omega0, L=10.0, W=2.5, n=800.0, alpha=25.0, N=1000):

        # Paramètres du camion
        self.m = m
        self.v0 = v0
        self.theta0 = theta0
        self.theta0 = np.radians(theta0)
        self.omega0 = omega0

        self.L = L
        self.W = W
        self.area = L * W
        self.n = n
        self.alpha = np.radians(alpha)
        self.N = N

        # Conditions initiales
        self.initial = np.array([0.0, 0.0, self.theta0,
                                 -self.v0 * np.sin(self.alpha), self.v0 * np.cos(self.alpha), self.omega0])
        
        # Inertie du camion
        self.I = (1 / 12) * m * (L ** 2 + W ** 2)

        # Méthode de la valeur moyenne (Cours 6)
        self.xi = rng.uniform(-W / 2, W / 2, size=(self.N))
        self.zêta = rng.uniform(-L / 2, L / 2, size=(self.N))
