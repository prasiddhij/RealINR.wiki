<html>
<body>
<!--StartFragment--><h1><span>Technical Architecture</span></h1><h2><span>Overview</span></h2><p><span>REALINR consists of two separate application environments:</span></p><ol start="1"><li><p><span>GitHub Pages frontend.</span></p></li><li><p><span>Cloudflare Worker application.</span></p></li></ol><p><span>Both are maintained within the same repository but have independent deployment processes.</span></p><h2><span>Technology Stack</span></h2>
Component | Technology
-- | --
Frontend | HTML5
Styling | CSS3
Application logic | Vanilla JavaScript
Backend application | Python
Exchange-rate data | Frankfurter API
Charts | Browser-generated SVG
Local persistence | localStorage
Testing | Python unittest and frontend validation
Automation | GitHub Actions
Deployment | GitHub Pages and Cloudflare Workers

<h2><span>Frontend Architecture</span></h2><p><span>The frontend is maintained in the </span><code><span>docs/</span></code><span> directory.</span></p><p><span>Principal components include:</span></p><ul><li><p><code><span>index.html</span></code></p></li><li><p><code><span>app.js</span></code></p></li><li><p><code><span>expansion.js</span></code></p></li><li><p><code><span>navigation.js</span></code></p></li><li><p><code><span>quant-lab.js</span></code></p></li><li><p><code><span>execution-lab.js</span></code></p></li><li><p><code><span>research-studio.js</span></code></p></li><li><p><span>Associated CSS modules.</span></p></li></ul><p><span>The frontend handles user input, calculations, charts, reporting and browser-local persistence.</span></p><h2><span>Backend Architecture</span></h2><p><span>The Python application is maintained under </span><code><span>src/</span></code><span>.</span></p><p><span>Principal components include:</span></p><ul><li><p><code><span>calculations.py</span></code></p></li><li><p><code><span>worker.py</span></code></p></li></ul><p><span>The calculation layer handles financial arithmetic and validation, while the Worker provides the separate server-side application.</span></p><h2><span>Data Flow</span></h2><ol start="1"><li><p><span>The user enters financial inputs.</span></p></li><li><p><span>The application retrieves reference-rate data where available.</span></p></li><li><p><span>The calculation layer applies configured assumptions.</span></p></li><li><p><span>Results are validated and presented.</span></p></li><li><p><span>Users can export or locally retain selected records.</span></p></li></ol><h2><span>Deployment Separation</span></h2><p><span>GitHub Pages and Cloudflare Workers have independent deployment workflows.</span></p><p><span>A successful frontend deployment does not automatically deploy the Worker.</span></p><h2><span>Security Considerations</span></h2><ul><li><p><span>Credentials should never be committed to source code.</span></p></li><li><p><span>Sensitive payment information should not be stored in the application.</span></p></li><li><p><span>User-supplied files should be treated as untrusted input.</span></p></li><li><p><span>Browser-local records are not a secure financial records service.</span></p></li></ul><p><span>For implementation details, refer to </span><code><span>docs/TECHNICAL_ARCHITECTURE.md</span></code><span>.</span></p><!--EndFragment-->
</body>
</html>