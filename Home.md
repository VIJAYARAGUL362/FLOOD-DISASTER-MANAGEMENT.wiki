<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌊 Flood Disaster Management API</h1>
<p>Welcome to the <strong>Flood Disaster Management API</strong>, a <span style="color: #1E90FF;">FastAPI-based</span> machine learning service for predicting flood risks and impacts. This tool empowers disaster preparedness with a dual-model approach:</p>
<ul>
<li><span style="color: #32CD32;"><strong>/predict/happen</strong></span>: Uses a Random Forest model to forecast the likelihood of a flood based on eight features: Latitude, Longitude, duration, time, Rainfall, Elevation, Slope, and distance. 🌧️</li>
<li><span style="color: #FF4500;"><strong>/predict/damage</strong></span>: Employs an XGBoost model to estimate potential damage severity or cost using the same eight features. 💥</li>
</ul>
<hr>
<h2>🚀 Project Overview</h2>
<p>This API is designed for applications in <span style="font-weight: bold;">natural disaster forecasting</span>, <span style="font-weight: bold;">emergency planning</span>, and <span style="font-weight: bold;">insurance risk assessment</span>. By leveraging <span style="color: #FFD700;">geospatial and environmental features</span>, it provides actionable insights for decision-making.</p>
<ul>
<li><strong>Repository</strong>: <a href="https://github.com/VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT">VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT</a></li>
<li><strong>Deployment</strong>: Hosted on <a href="https://render.com/">Render’s Free Tier</a> with automatic scaling. 🖥️</li>
<li><strong>Tech Stack</strong>: FastAPI, Python, Random Forest, XGBoost, joblib, NumPy, Pydantic.</li>
</ul>
<hr>
<h2>📚 Table of Contents</h2>
<ul>
<li><a href="https://grok.com/wiki/Setup">Setup Guide</a>: Deploy the API on Render or locally.</li>
<li><a href="https://grok.com/wiki/API-Endpoints">API Endpoints</a>: Use <code>/predict/happen</code> and <code>/predict/damage</code>.</li>
<li><a href="https://grok.com/wiki/Troubleshooting">Troubleshooting</a>: Fix issues like build failures or cold starts. ⚠️</li>
<li><a href="https://grok.com/wiki/Contributing">Contributing</a>: Guidelines for contributing.</li>
</ul>
<hr>
<h2>🌟 Key Features</h2>

Feature | Description
-- | --
Dual-Model Risk Assessment | Combines Random Forest and XGBoost using 8 features for comprehensive flood prediction.
FastAPI Framework | High-performance API with Swagger UI at /docs.
Render Deployment | Free hosting with 750 hours/month, ideal for prototyping.
Geospatial Inputs | Uses Latitude, Longitude, Rainfall, and more for accurate predictions.


<hr>
<h2>🛠️ Quick Start</h2>
<ol>
<li>Clone the repository:<pre><code class="language-bash">git clone https://github.com/VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT.git
</code></pre>
</li>
<li>Install dependencies:<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
</li>
<li>Run locally:<pre><code class="language-bash">uvicorn main:app --host 0.0.0.0 --port 8000
</code></pre>
</li>
<li>Access Swagger UI at <code>http://localhost:8000/docs</code>.</li>
</ol>
<p>For Render deployment, see <a href="https://grok.com/wiki/Setup">Setup</a>.</p>
<hr>
<h2>❓ Need Help?</h2>
<p>Check <a href="https://grok.com/wiki/Troubleshooting">Troubleshooting</a> for solutions to issues like:</p>
<ul>
<li>Fixing <code>requirements.txt</code> errors.</li>
<li>Handling Render cold starts.</li>
<li>Debugging model input errors.</li>
</ul>
<hr>
<h2>🤝 Contributing</h2>
<p>We welcome contributions! See <a href="https://grok.com/wiki/Contributing">Contributing</a> for guidelines.</p>
<p><span style="color: #FFD700;">Let’s make flood prediction smarter together!</span> 🌍</p></body></html><!--EndFragment-->
</body>
</html>🌊 Flood Disaster Management API
Welcome to the Flood Disaster Management API, a FastAPI-based machine learning service for predicting flood risks and impacts. This tool empowers disaster preparedness with a dual-model approach:

/predict/happen: Uses a Random Forest model to forecast the likelihood of a flood based on eight features: Latitude, Longitude, duration, time, Rainfall, Elevation, Slope, and distance. 🌧️
/predict/damage: Employs an XGBoost model to estimate potential damage severity or cost using the same eight features. 💥


🚀 Project Overview
This API is designed for applications in natural disaster forecasting, emergency planning, and insurance risk assessment. By leveraging geospatial and environmental features, it provides actionable insights for decision-making.

Repository: [VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT](https://github.com/VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT)
Deployment: Hosted on [Render’s Free Tier](https://render.com/) with automatic scaling. 🖥️
Tech Stack: FastAPI, Python, Random Forest, XGBoost, joblib, NumPy, Pydantic.


📚 Table of Contents

[Setup Guide](https://grok.com/wiki/Setup): Deploy the API on Render or locally.
[API Endpoints](https://grok.com/wiki/API-Endpoints): Use /predict/happen and /predict/damage.
[Troubleshooting](https://grok.com/wiki/Troubleshooting): Fix issues like build failures or cold starts. ⚠️
[Contributing](https://grok.com/wiki/Contributing): Guidelines for contributing.


🌟 Key Features



Feature
Description



Dual-Model Risk Assessment
Combines Random Forest and XGBoost using 8 features for comprehensive flood prediction.


FastAPI Framework
High-performance API with Swagger UI at /docs.


Render Deployment
Free hosting with 750 hours/month, ideal for prototyping.


Geospatial Inputs
Uses Latitude, Longitude, Rainfall, and more for accurate predictions.



🛠️ Quick Start

Clone the repository:git clone https://github.com/VIJAYARAGUL362/FLOOD-DISASTER-MANAGEMENT.git


Install dependencies:pip install -r requirements.txt


Run locally:uvicorn main:app --host 0.0.0.0 --port 8000


Access Swagger UI at http://localhost:8000/docs.

For Render deployment, see [Setup](https://grok.com/wiki/Setup).

❓ Need Help?
Check [Troubleshooting](https://grok.com/wiki/Troubleshooting) for solutions to issues like:

Fixing requirements.txt errors.
Handling Render cold starts.
Debugging model input errors.


🤝 Contributing
We welcome contributions! See [Contributing](https://grok.com/wiki/Contributing) for guidelines.
Let’s make flood prediction smarter together! 🌍