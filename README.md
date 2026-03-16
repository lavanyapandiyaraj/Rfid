<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RFID Management System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            padding: 40px;
        }

        .section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 8px;
            border-left: 4px solid #667eea;
        }

        .section h2 {
            color: #333;
            margin-bottom: 20px;
            font-size: 1.5em;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: #555;
            font-weight: 500;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1em;
            transition: border-color 0.3s;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 5px rgba(102, 126, 234, 0.3);
        }

        button {
            background: #667eea;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            font-weight: 600;
            transition: background 0.3s;
            width: 100%;
            margin-top: 10px;
        }

        button:hover {
            background: #764ba2;
        }

        button:active {
            transform: scale(0.98);
        }

        .tag-list {
            background: white;
            padding: 20px;
            border-radius: 5px;
            max-height: 400px;
            overflow-y: auto;
        }

        .tag-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px;
            border-bottom: 1px solid #eee;
            background: white;
            margin-bottom: 8px;
            border-radius: 4px;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
        }

        .tag-item:last-child {
            border-bottom: none;
        }

        .tag-info {
            flex: 1;
        }

        .tag-id {
            font-weight: 600;
            color: #333;
        }

        .tag-status {
            font-size: 0.9em;
            color: #666;
            margin-top: 4px;
        }

        .status-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            font-weight: 600;
        }

        .status-active {
            background: #d4edda;
            color: #155724;
        }

        .status-inactive {
            background: #f8d7da;
            color: #721c24;
        }

        .btn-delete {
            background: #dc3545;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.9em;
            margin-left: 10px;
        }

        .btn-delete:hover {
            background: #c82333;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 20px;
        }

        .stat-box {
            background: white;
            padding: 15px;
            border-radius: 5px;
            text-align: center;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
        }

        .stat-number {
            font-size: 2em;
            font-weight: bold;
            color: #667eea;
        }

        .stat-label {
            color: #666;
            font-size: 0.9em;
            margin-top: 5px;
        }

        .alert {
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
            display: none;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        @media (max-width: 768px) {
            .content {
                grid-template-columns: 1fr;
            }

            header h1 {
                font-size: 1.8em;
            }

            .stats {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>📡 RFID Management System</h1>
            <p>Manage and track RFID tags and devices</p>
        </header>

        <div class="content">
            <!-- Left Section: Add New Tag -->
            <div class="section">
                <h2>Register New RFID Tag</h2>
                <div id="alert" class="alert"></div>

                <form id="rfidForm">
                    <div class="form-group">
                        <label for="tagId">Tag ID:</label>
                        <input type="text" id="tagId" placeholder="e.g., RFID-001" required>
                    </div>

                    <div class="form-group">
                        <label for="itemName">Item Name:</label>
                        <input type="text" id="itemName" placeholder="e.g., Laptop, Asset#123" required>
                    </div>

                    <div class="form-group">
                        <label for="itemType">Item Type:</label>
                        <select id="itemType" required>
                            <option value="">-- Select Type --</option>
                            <option value="Equipment">Equipment</option>
                            <option value="Inventory">Inventory</option>
                            <option value="Personnel">Personnel Badge</option>
                            <option value="Vehicle">Vehicle</option>
                            <option value="Other">Other</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="location">Location:</label>
                        <input type="text" id="location" placeholder="e.g., Warehouse A, Room 101" required>
                    </div>

                    <div class="form-group">
                        <label for="owner">Owner/Assigned To:</label>
                        <input type="text" id="owner" placeholder="e.g., John Doe" required>
                    </div>

                    <div class="form-group">
                        <label for="notes">Notes:</label>
                        <textarea id="notes" rows="3" placeholder="Additional information..."></textarea>
                    </div>

                    <button type="submit">Register RFID Tag</button>
                </form>

                <div class="stats">
                    <div class="stat-box">
                        <div class="stat-number" id="totalTags">0</div>
                        <div class="stat-label">Total Tags</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="activeTags">0</div>
                        <div class="stat-label">Active Tags</div>
                    </div>
                </div>
            </div>

            <!-- Right Section: Tag List -->
            <div class="section">
                <h2>Registered RFID Tags</h2>
                <div class="tag-list" id="tagList">
                    <p style="color: #999; text-align: center; padding: 20px;">No tags registered yet.</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // RFID Tag Management System
        class RFIDSystem {
            constructor() {
                this.tags = this.loadFromLocalStorage();
                this.form = document.getElementById('rfidForm');
                this.tagList = document.getElementById('tagList');
                this.alert = document.getElementById('alert');
                this.totalTagsEl = document.getElementById('totalTags');
                this.activeTagsEl = document.getElementById('activeTags');

                this.init();
            }

            init() {
                this.form.addEventListener('submit', (e) => this.addTag(e));
                this.renderTags();
                this.updateStats();
            }

            addTag(e) {
                e.preventDefault();

                const tag = {
                    id: document.getElementById('tagId').value,
                    itemName: document.getElementById('itemName').value,
                    itemType: document.getElementById('itemType').value,
                    location: document.getElementById('location').value,
                    owner: document.getElementById('owner').value,
                    notes: document.getElementById('notes').value,
                    status: 'Active',
                    createdAt: new Date().toLocaleString(),
                    uuid: Date.now() // Unique identifier
                };

                // Check for duplicate tag ID
                if (this.tags.some(t => t.id === tag.id)) {
                    this.showAlert('Tag ID already exists!', 'error');
                    return;
                }

                this.tags.push(tag);
                this.saveToLocalStorage();
                this.renderTags();
                this.updateStats();
                this.form.reset();
                this.showAlert('RFID tag registered successfully!', 'success');
            }

            deleteTag(uuid) {
                if (confirm('Are you sure you want to delete this tag?')) {
                    this.tags = this.tags.filter(tag => tag.uuid !== uuid);
                    this.saveToLocalStorage();
                    this.renderTags();
                    this.updateStats();
                    this.showAlert('Tag deleted successfully!', 'success');
                }
            }

            toggleTagStatus(uuid) {
                const tag = this.tags.find(t => t.uuid === uuid);
                if (tag) {
                    tag.status = tag.status === 'Active' ? 'Inactive' : 'Active';
                    this.saveToLocalStorage();
                    this.renderTags();
                    this.updateStats();
                }
            }

            renderTags() {
                if (this.tags.length === 0) {
                    this.tagList.innerHTML = '<p style="color: #999; text-align: center; padding: 20px;">No tags registered yet.</p>';
                    return;
                }

                this.tagList.innerHTML = this.tags.map(tag => `
                    <div class="tag-item">
                        <div class="tag-info">
                            <div class="tag-id">${tag.id} - ${tag.itemName}</div>
                            <div class="tag-status">
                                <strong>Type:</strong> ${tag.itemType} | 
                                <strong>Location:</strong> ${tag.location} | 
                                <strong>Owner:</strong> ${tag.owner}
                            </div>
                            <div class="tag-status">
                                <strong>Registered:</strong> ${tag.createdAt}
                            </div>
                            ${tag.notes ? `<div class="tag-status"><strong>Notes:</strong> ${tag.notes}</div>` : ''}
                            <span class="status-badge ${tag.status === 'Active' ? 'status-active' : 'status-inactive'}" 
                                  onclick="rfidSystem.toggleTagStatus(${tag.uuid})" 
                                  style="cursor: pointer; margin-top: 8px;">
                                ${tag.status}
                            </span>
                        </div>
                        <button class="btn-delete" onclick="rfidSystem.deleteTag(${tag.uuid})">Delete</button>
                    </div>
                `).join('');
            }

            updateStats() {
                this.totalTagsEl.textContent = this.tags.length;
                this.activeTagsEl.textContent = this.tags.filter(tag => tag.status === 'Active').length;
            }

            showAlert(message, type) {
                this.alert.textContent = message;
                this.alert.className = `alert alert-${type}`;
                this.alert.style.display = 'block';

                setTimeout(() => {
                    this.alert.style.display = 'none';
                }, 3000);
            }

            saveToLocalStorage() {
                localStorage.setItem('rfidTags', JSON.stringify(this.tags));
            }

            loadFromLocalStorage() {
                const data = localStorage.getItem('rfidTags');
                return data ? JSON.parse(data) : [];
            }
        }

        // Initialize the RFID System
        const rfidSystem = new RFIDSystem();
    </script>
</body>
</html>
