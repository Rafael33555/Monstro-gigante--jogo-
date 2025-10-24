# Monstro-gigante--jogo-
Um jogo de monstro gigante bem difícil (impossível)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Monstro Gigante - Web 3D Jogável</title>
    <link rel="manifest" href="manifest.json">
    <style>
        body { margin: 0; overflow: hidden; background: #000; color: white; font-family: Arial; }
        #info { position: absolute; top: 10px; left: 10px; z-index: 1; }
        #controls { position: absolute; bottom: 10px; left: 10px; z-index: 1; }
        button { margin: 5px; padding: 10px; font-size: 16px; }
        #gameOver { display: none; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(255, 0, 0, 0.9); padding: 20px; text-align: center; z-index: 2; }
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
    <div id="info">Cidade: 1 | Vida: 100 | Defesa: Pronta</div>
    <div id="controls">
        <button id="moveUp">Cima</button><br>
        <button id="moveDown">Baixo</button><br>
        <button id="moveLeft">Esquerda</button>
        <button id="moveRight">Direita</button><br>
        <button id="attackBtn">Atacar</button><br>
        <button id="defendBtn">Defender</button><br>
        <button id="cameraBtn">Mudar Câmera</button>
    </div>
    <div id="gameOver">
        <h2>Você perdeu!</h2>
        <p>Tente novamente.</p>
        <button id="okBtn">OK</button>
    </div>
    <script>
        // Cena 3D
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer();
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // Criar textura procedural para pele de monstro (escamas verdes)
        const canvas = document.createElement('canvas');
        canvas.width = 256;
        canvas.height = 256;
        const ctx = canvas.getContext('2d');
        ctx.fillStyle = '#006400'; // Base verde escura
        ctx.fillRect(0, 0, 256, 256);
        for (let i = 0; i < 100; i++) {
            ctx.fillStyle = '#32CD32'; // Escamas verde claro
            ctx.beginPath();
            ctx.arc(Math.random() * 256, Math.random() * 256, Math.random() * 10 + 5, 0, Math.PI * 2);
            ctx.fill();
        }
        const texture = new THREE.CanvasTexture(canvas);
        texture.wrapS = THREE.RepeatWrapping;
        texture.wrapT = THREE.RepeatWrapping;
        texture.repeat.set(2, 2); // Repetir para cobrir

        // Material com textura e iluminação
        const monsterMaterial = new THREE.MeshLambertMaterial({ map: texture });

        // Modelo 3D Básico do Monstro (Grupo com partes)
        const monsterGroup = new THREE.Group();
        // Corpo (caixa alongada)
        const bodyGeometry = new THREE.BoxGeometry(2, 3, 1);
        const body = new THREE.Mesh(bodyGeometry, monsterMaterial);
        body.position.set(0, 0, 0);
        monsterGroup.add(body);
        // Cabeça (esfera)
        const headGeometry = new THREE.SphereGeometry(1);
        const head = new THREE.Mesh(headGeometry, monsterMaterial);
        head.position.set(0, 2, 0);
        monsterGroup.add(head);
        // Braço esquerdo (cilindro)
        const armGeometry = new THREE.CylinderGeometry(0.3, 0.3, 2);
        const leftArm = new THREE.Mesh(armGeometry, monsterMaterial);
        leftArm.position.set(-1.5, 0.5, 0);
        monsterGroup.add(leftArm);
        // Braço direito
        const rightArm = new THREE.Mesh(armGeometry, monsterMaterial);
        rightArm.position.set(1.5, 0.5, 0);
        monsterGroup.add(rightArm);
        // Orientar de costas para a câmera (olhando para Z positivo)
        monsterGroup.rotation.y = Math.PI; // Rotação de 180 graus
        monsterGroup.position.set(0, 1, 0);
        scene.add(monsterGroup);

        // Luz para iluminação (direcional + ambiente para corrigir tela preta)
        const light = new THREE.DirectionalLight(0xffffff, 1);
        light.position.set(10, 10, 5);
        scene.add(light);
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.5); // Luz ambiente adicionada
        scene.add(ambientLight);

        // Escudo (esfera azul, invisível inicialmente)
        const shieldGeometry = new THREE.SphereGeometry(3);
        const shieldMaterial = new THREE.MeshBasicMaterial({ color: 0x0000ff, transparent: true, opacity: 0.5 });
        const shield = new THREE.Mesh(shieldGeometry, shieldMaterial);
        shield.position.copy(monsterGroup.position);
        shield.visible = false;
        scene.add(shield);

        // Prédios (cubos cinzas)
        let buildings = [];
        let enemies = [];
        let projectilesPlayer = []; // Projéteis do jogador
        let projectilesEnemy = []; // Projéteis dos inimigos
        let explosions = []; // Efeitos de explosão
        let city = 1;
        let health = 100;
        let gameOver = false;
        let gameOverShown = false;
        let enemyAttackTimer = 0; // Timer para ataques dos inimigos
        let shieldActive = false;
        let shieldTimer = 0;
        let shieldCooldown = 0;
        let cameraMode = 0; // 0: atrás, 1: lateral

        // Flags de movimento
        let moveUp = false;
        let moveDown = false;
        let moveLeft = false;
        let moveRight = false;

        // Inicializar cidade
        function initCity() {
            buildings.forEach(b => scene.remove(b));
            enemies.forEach(e => scene.remove(e));
            projectilesPlayer.forEach(p => scene.remove(p));
            projectilesEnemy.forEach(p => scene.remove(p));
            explosions.forEach(ex => scene.remove(ex));
            buildings = [];
            enemies = [];
            projectilesPlayer = [];
            projectilesEnemy = [];
            explosions = [];

            for (let i = 0; i < 20 + city * 5; i++) {
                const building = new THREE.Mesh(new THREE.BoxGeometry(1, Math.random() * 5 + 1, 1), new THREE.MeshBasicMaterial({ color: 0x808080 }));
                building.position.set(Math.random() * 100 - 50, 0, Math.random() * 100 - 50);
                buildings.push(building);
                scene.add(building);
            }

            // 50 inimigos fixos + escalados por cidade (cubos azuis)
            for (let i = 0; i < 50 + city * 2; i++) {
                const enemy = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshBasicMaterial({ color: 0x0000ff }));
                enemy.position.set(Math.random() * 100 - 50, 1, Math.random() * 100 - 50);
                // Adicionar direções aleatórias para movimento
                enemy.userData = {
                    dirX: (Math.random() - 0.5) * 0.2, // Velocidade aleatória em X
                    dirY: (Math.random() - 0.5) * 0.2, // Velocidade aleatória em Y
                    dirZ: (Math.random() - 0.5) * 0.2  // Velocidade aleatória em Z
                };
                enemies.push(enemy);
                scene.add(enemy);
            }

            health = 100;
            gameOver = false;
            gameOverShown = false;
            document.getElementById('gameOver').style.display = 'none';
            camera.position.set(0, 10, 20);
            camera.lookAt(monsterGroup.position);
        }
        initCity();

        // Função para adicionar listeners (suporte a mouse e toque)
        function addMovementListeners(buttonId, setFlag, flagValue) {
            const button = document.getElementById(buttonId);
            button.addEventListener('mousedown', () => setFlag(flagValue));
            button.addEventListener('touchstart', (e) => { e.preventDefault(); setFlag(flagValue); });
            button.addEventListener('mouseup', () => setFlag(false));
            button.addEventListener('touchend', () => setFlag(false));
            button.addEventListener('mouseleave', () => setFlag(false));
        }

        // Controles (movimento contínuo com suporte a toque)
        addMovementListeners('moveUp', (val) => moveUp = val, true);
        addMovementListeners('moveDown', (val) => moveDown = val, true);
        addMovementListeners('moveLeft', (val) => moveLeft = val, true);
        addMovementListeners('moveRight', (val) => moveRight = val, true);
        document.getElementById('attackBtn').addEventListener('click', attack);
        document.getElementById('defendBtn').addEventListener('click', defend);
        document.getElementById('cameraBtn').addEventListener('click', toggleCamera);

        function attack() {
            const projectile = new THREE.Mesh(new THREE.SphereGeometry(0.5), new THREE.MeshBasicMaterial({ color: 0xffff00 }));
            projectile.position.copy(monsterGroup.position);
            projectile.position.y += 1;
            projectilesPlayer.push(projectile);
            scene.add(projectile);
        }

        function defend() {
            if (shieldCooldown <= 0) {
                shieldActive = true;
                shield.visible = true;
                shieldTimer = 3; // Duração de 3 segundos
                shieldCooldown = 5; // Cooldown de 5 segundos
            }
        }

        function toggleCamera() {
            cameraMode = (cameraMode + 1) % 2; // Alterna entre 0 e 1
        }

        // Função para criar explosão
        function createExplosion(position) {
            const explosion = new THREE.Mesh(new THREE.SphereGeometry(1.5), new THREE.MeshBasicMaterial({ color: 0xff0000, transparent: true, opacity: 0.8 }));
            explosion.position.copy(position);
            explosion.userData = { timer: 0.5 }; // Duração de 0.5 segundos
            explosions.push(explosion);
            scene.add(explosion);
        }

        // Loop do jogo
        function animate() {
            requestAnimationFrame(animate);

            if (gameOver) {
                if (!gameOverShown) {
                    document.getElementById('gameOver').style.display = 'block';
                    gameOverShown = true;
                }
                return;
            }

            enemyAttackTimer += 0.1;
            shieldTimer -= 0.016; // Decremento por frame (~60 FPS)
            shieldCooldown -= 0.016;

            if (shieldTimer <= 0) {
                shieldActive = false;
                shield.visible = false;
            }

            // Salvar posição anterior para colisão
            const prevPosition = monsterGroup.position.clone();

            // Movimento contínuo do monstro (ultra-rápido)
            if (moveUp) monsterGroup.position.z -= 3;
            if (moveDown) monsterGroup.position.z += 3;
            if (moveLeft) monsterGroup.position.x -= 3;
            if (moveRight) monsterGroup.position.x += 3;

            // Colisão com limites da cidade (impedir sair)
            monsterGroup.position.x = Math.max(-50, Math.min(50, monsterGroup.position.x));
            monsterGroup.position.z = Math.max(-50, Math.min(50, monsterGroup.position.z));

            // Colisão com prédios
            let collision = false;
            buildings.forEach(b => {
                if (monsterGroup.position.distanceTo(b.position) < 2.5) { // Raio aproximado para monstro + prédio
                    collision = true;
                }
            });
            if (collision) {
                monsterGroup.position.copy(prevPosition); // Reverter movimento
            }

            // Movimento aleatório dos inimigos em todas as direções
            enemies.forEach(e => {
                // Aplicar movimento aleatório
                e.position.x += e.userData.dirX;
                e.position.y += e.userData.dirY;
                e.position.z += e.userData.dirZ;

                // Bater nas bordas e inverter direção (como bouncing)
                if (e.position.x < -50 || e.position.x > 50) e.userData.dirX *= -1;
                if (e.position.y < 0 || e.position.y > 10) e.userData.dirY *= -1; // Limitar altura
                if (e.position.z < -50 || e.position.z > 50) e.userData.dirZ *= -1;

                if (e.position.distanceTo(monsterGroup.position) < 3) {
                    health -= 0.5; // Ataque corpo a corpo
                }
                // Ataque com projéteis (a cada 2 segundos, ajustado por cidade)
                if (enemyAttackTimer > 2 / city) {
                    const enemyProjectile = new THREE.Mesh(new THREE.SphereGeometry(0.3), new THREE.MeshBasicMaterial({ color: 0x00ff00 }));
                    enemyProjectile.position.copy(e.position);
                    enemyProjectile.position.y += 1;
                    // Direcionar para o monstro
                    const direction = new THREE.Vector3().subVectors(monsterGroup.position, e.position).normalize();
                    enemyProjectile.userData = { direction: direction };
                    projectilesEnemy.push(enemyProjectile);
                    scene.add(enemyProjectile);
                }
            });

            if (enemyAttackTimer > 2 / city) enemyAttackTimer = 0; // Reset timer

            // Movimento dos projéteis do jogador (mais rápido)
            projectilesPlayer.forEach(p => {
                p.position.z -= 1.0; // Velocidade aumentada
                // Colisão com prédios
                buildings.forEach(b => {
                    if (p.position.distanceTo(b.position) < 1.5 && !b.destroyed) {
                        b.destroyed = true;
                        createExplosion(b.position); // Criar explosão
                        scene.remove(b);
                        scene.remove(p);
                        projectilesPlayer.splice(projectilesPlayer.indexOf(p), 1);
                    }
                });
                // Colisão com inimigos
                enemies.forEach(e => {
                    if (p.position.distanceTo(e.position) < 1.5) {
                        createExplosion(e.position); // Criar explosão na morte do inimigo
                        scene.remove(e);
                        enemies.splice(enemies.indexOf(e), 1);
                        scene.remove(p);
                        projectilesPlayer.splice(projectilesPlayer.indexOf(p), 1);
                    }
                });
            });

            // Movimento dos projéteis inimigos (persistentes, sem remoção por posição)
            projectilesEnemy.forEach(p => {
                p.position.add(p.userData.direction.clone().multiplyScalar(0.3)); // Movimento na direção do monstro
                // Colisão com monstro ou escudo
                if (shieldActive && p.position.distanceTo(monsterGroup.position) < 3) {
                    // Bloqueado pelo escudo
                    scene.remove(p);
                    projectilesEnemy.splice(projectilesEnemy.indexOf(p), 1);
                } else if (!shieldActive && p.position.distanceTo(monsterGroup.position) < 2) {
                    health -= 10; // Dano do projétil
                    scene.remove(p);
                    projectilesEnemy.splice(projectilesEnemy.indexOf(p), 1);
                }
                // Removido: condição de remoção por sair da tela
            });

            // Atualizar explosões
            explosions.forEach(ex => {
                ex.userData.timer -= 0.016;
                if (ex.userData.timer <= 0) {
                    scene.remove(ex);
                    explosions.splice(explosions.indexOf(ex), 1);
                }
            });

            // Atualizar posição do escudo
            shield.position.copy(monsterGroup.position);

            // Verificar vitória
            if (buildings.every(b => b.destroyed)) {
                city = city < 4 ? city + 1 : 1;
                initCity();
            }

            // Verificar derrota
