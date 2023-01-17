Issue: https://github.com/shiv15/ev-backend/issues/4

Change the table name from customers to users

### Changes

Added migration file.

**migrations/20230117184000-change-table-name-user.js**
```
module.exports = {
    async up(queryInterface, Sequelize) {
      const transaction = await queryInterface.sequelize.transaction();
      try {
        await queryInterface.renameTable(
          'Customers',
          'Users'
        );
        await transaction.commit();
      } catch (err) {
        await transaction.rollback();
        throw err;
      }
    }
  };
```