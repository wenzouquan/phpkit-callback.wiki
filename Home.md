Welcome to the phpkit-callback wiki!

	public function afterSave() {
		parent::afterSave();
		//保存权限
		$data = $this->callbackForRole->fire();
	}

	public function setRoleId($RoleId) {
		$this->callbackForRole = new \phpkit\callback\Callback();
		if (!empty($this->id)) {
			$this->callbackForRole->fire();
		}
		$_this = $this;
		$this->callbackForRole->add(function ($params) use ($_this, $RoleId) {
			$model = new AddonAuthUser();
			$model->UserId = $_this->id;
			$model->RoleId = $RoleId;
			$bool = $model->save();
			if ($bool == false) {
				foreach ($model->getMessages() as $message) {
					$messages[] = $message;
				}
				if (is_array($messages)) {
					$msg = implode(",", $messages);
				}
				return $msg;
			}
		});
	}