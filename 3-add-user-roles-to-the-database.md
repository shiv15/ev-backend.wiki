Issue: https://github.com/shiv15/ev-backend/issues/3

Currently, there are no roles within the user or any type of authorization. Add the following two roles:
1. Admin: Access to read, write, delete, and edit.
2. User: Access to read.

Changes:
1. Create a column to the table: `Customer`, called `Roles`.
2. Add the checks for each of the crud operations whenever they are added.

### Changes

Added migration file.

**migrations/20230117182600-add-roles-column.js**

```
module.exports = {
    async up(queryInterface, Sequelize) {
      const transaction = await queryInterface.sequelize.transaction();
      try {
        await queryInterface.addColumn(
          'Customers',
          'roles',
          {
            type: Sequelize.DataTypes.STRING,
            allowNull: false,
            defaultValue: "user"
          },
          { transaction }
        );
        await transaction.commit();
      } catch (err) {
        await transaction.rollback();
        throw err;
      }
    }
  };

```


