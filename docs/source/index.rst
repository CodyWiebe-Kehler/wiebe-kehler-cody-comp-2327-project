.. Bank Account Manager documentation master file, created by
   sphinx-quickstart on Thu Dec  3 14:26:30 2026.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Bank Account Manager documentation
==================================

Add your content using ``reStructuredText`` syntax. See the
`reStructuredText <https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html>`_
documentation for details.


.. toctree::
   :maxdepth: 2
   :caption: Contents:

.. account package
.. automodule:: account.account_status
   :members:
.. automodule:: account.bank_account
   :members:
.. automodule:: account.client
   :members:

.. events package
.. automodule:: events.event_listener
   :members:
.. automodule:: events.event
   :members:
.. automodule:: events.logging_listener
   :members:

.. fee package
.. automodule:: fee.base_percentage_fee_strategy
   :members:
.. automodule:: fee.fee_strategy
   :members:
.. automodule:: fee.percentage_fee_strategy
   :members:
.. transaction package
.. automodule:: transaction.transaction
   :members:
.. automodule:: transaction.transaction_status
   :members:
.. automodule:: transaction.bank_transfer_transaction
   :members:
.. automodule:: transaction.credit_card_transaction
   :members:

.. ui package
.. automodule:: ui.client_services_about_dialog
   :members:
.. automodule:: ui.client_services_window
   :members:
.. automodule:: ui.client_transaction_dialog
   :members:
.. ui.base
.. automodule:: ui.base.about_dialog
   :members:
.. automodule:: ui.base.main_window
   :members:
.. automodule:: ui.base.transaction_dialog
   :members:

.. tests
.. automodule:: tests.test_account_status
   :members:
.. automodule:: tests.test_bank_account
   :members:
.. automodule:: tests.test_bank_transfer_transaction
   :members:
.. automodule:: tests.test_base_percentage_fee_strategy
   :members:
.. automodule:: tests.test_client
   :members:
.. automodule:: tests.test_credit_card_transaction
   :members:
.. automodule:: tests.test_event
   :members:
.. automodule:: tests.test_logging_listener
   :members:
.. automodule:: tests.test_percentage_fee_strategy
   :members:
.. automodule:: tests.test_transaction_status
   :members: