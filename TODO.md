# TODO: Separate HTML, CSS, and JS for Dashboard Page

- [x] Create dashboard.css: Extract CSS from <style> tag in dashboard.html
- [x] Create dashboard.js: Extract JS from <script> tag in dashboard.html
- [x] Edit dashboard.html: Remove inline <style> and <script>, add <link> for CSS and <script src> for JS
- [x] Test the separated files to ensure functionality remains intact

# TODO: Implement Save Order Button Functionality

- [x] Modify checkout function to save all orders (direct and table) to db.sales for reports
- [x] Ensure cart is cleared after saving to hide content from cashier
- [x] Preserve order data in reports without deleting it

# TODO: Add New Dashboard Cards and Remove Archives

- [x] Edit dashboard.html: Update stats-grid to include new cards for net profit and delivery orders, remove archives card, adjust existing cards
- [x] Edit dashboard.js: Update updateDashboard function to calculate and display net profit, delivery sales amount and count, remove archives-related code
- [x] Test the changes to ensure dashboard displays correctly with new cards
